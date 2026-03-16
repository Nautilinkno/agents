# CLAUDE.md — Nautilinkno Project Context

This file provides persistent context for Claude Code sessions.
Read this before making any changes to the codebase.

---

## Project Overview

Nautilinkno is a platform for private yacht caretaking and management.
It serves caretakers, captains, engineers, and management companies.
The platform helps with vessel maintenance, crew coordination, owner
relations, and operational workflows.

The codebase is being migrated from a monorepo (`esbran/naclh2o`) into
three separate repositories that communicate only via HTTP APIs.

---

## Repositories

| Repo | Purpose |
|---|---|
| `Nautilinkno/services` | Backend API — all business logic, data, auth |
| `Nautilinkno/boat-service-web` | Web frontend application |
| `Nautilinkno/caretaker-mobile-app` | Mobile application |
| `esbran/naclh2o` | Original monorepo — source for migration |

All cross-repo communication goes through HTTP APIs only.
No shared imports across repo boundaries.
All secrets go in `.env` files — never committed.
Always update `.env.example` when adding new variables.

---

## Tech Stack

- **Backend**: Node.js / TypeScript
- **Web**: React / TypeScript
- **Mobile**: React Native / TypeScript
- **Model deployment**: Azure AI Foundry (gpt-5 for R2D2/R5D4/4LOM, gpt-4.1 for C3PO/TC14)

---

## Domain Vocabulary

Use correct maritime industry terminology. This matters for user-facing features.

| Use | Not |
|---|---|
| Vessel | Boat |
| Defect / Snag | Bug (maintenance context) |
| Job card / Work order | Ticket (maintenance context) |
| Running hours | Usage hours |
| Planned Maintenance System (PMS) | Maintenance tracker |
| Refit | Renovation |
| Yard period | Downtime |
| Captain / Master | Manager (of vessel) |
| C3PO | Janitor, watchman |
| Flag state | Country of registration |
| Charter guest | Customer (charter context) |

---

## Agent System

The project uses a multi-agent AI system hosted in Azure AI Foundry
(project: `nauti`, resource: `nautiagent-resource`).

### Agent Registry

| Agent | Foundry Name | Model | Role |
|---|---|---|---|
| R2D2 | `R2D2` | gpt-5 | Orchestrator — single entry point for all tasks |
| C3PO | `C3PO` | gpt-4.1 | Business agent — yacht domain expert, requirements |
| R5D4 | `R5D4` | gpt-5 | R5D4 agent — builds features across all 3 repos |
| TC14 | `TC14` | gpt-4.1 | QA agent — tests against acceptance criteria |
| 4LOM | `4LOM` | gpt-5 | GitHub operations — Nautilinkno org |
| esbran4LOM | TBD | gpt-4.1 | GitHub operations — esbran personal account |

### Orchestration Pattern — Two Phases

**Phase 1: R2D2 Free Orchestration**
R2D2 receives every task and handles intake autonomously using tools:
- GitHub MCP (direct access, require_approval: never)
- C3PO (agent tool — consult for business decisions)
- Web search

R2D2 ends every response with exactly one routing signal:
- `DEVELOP` — task defined with acceptance criteria, send to pipeline
- `GITHUBOP` — GitHub operation only, no code needed
- `RESOLVED` — task handled during orchestration
- `BLOCKED` — needs human input

**Phase 2: Structured Pipeline (only when R2D2 outputs DEVELOP)**
```
R5D4 -> TC14 -> 4LOM (merge)
                 | FAILED
            R2D2 reviews -> DEVELOP (retry) or BLOCKED (escalate)
```

### Foundry Workflow (nautiflow)

The Foundry workflow `nautiflow` implements the hybrid pattern for
human-initiated tasks via the Foundry chat interface.
Phase 1: single InvokeAzureAgent node for R2D2.
Phase 2: structured nodes for R5D4, TC14, 4LOM.

### Agent Endpoints

Published agent endpoint pattern:
```
https://nautiagent-resource.services.ai.azure.com/api/projects/nauti/applications/{AgentName}/protocols/openai/responses?api-version=2025-11-15-preview
```

Authentication requires two headers:
```
Authorization: Bearer {token}
aml-user-token: {token}
```

Token scope: `https://ai.azure.com/.default`

---

## GitHub Actions

Two workflow files trigger on GitHub events and call R2D2:

| File | Trigger |
|---|---|
| `.github/workflows/issue-to-r2d2.yml` | Issue opened or reopened |
| `.github/workflows/comment-to-r2d2.yml` | Comment created (skips github-actions[bot]) |

### Required GitHub Secrets

| Secret | Value |
|---|---|
| `AZURE_TENANT_ID` | Azure tenant ID |
| `AZURE_CLIENT_ID` | Service principal client ID |
| `AZURE_CLIENT_SECRET` | Service principal client secret |
| `FOUNDRY_PROJECT_ENDPOINT` | `https://nautiagent-resource.services.ai.azure.com/api/projects/nauti` |

`GITHUB_TOKEN` is automatic.

### Pipeline Flow in GitHub Actions

```
Issue or Comment arrives
        |
Phase 1: R2D2 (always runs)
        |
DEVELOP  -> R5D4 -> TC14 -> 4LOM merge
                             | FAILED -> R2D2 reviews failure
GITHUBOP -> done (R2D2 executed via GitHub MCP)
RESOLVED -> done
BLOCKED  -> done (human notified)
```

---

## R2D2 Routing Signals

R2D2 must end every response with one of these exact words on its own line.
Checked with grep in GitHub Actions and Find() in Foundry workflow YAML.
No colons — colons break the YAML compact mapping parser in Foundry.

```
DEVELOP    task approved by C3PO, full dev task definition included
GITHUBOP   GitHub operation executed directly, no code needed
RESOLVED   question answered or task completed during orchestration
BLOCKED    needs human input, cannot proceed
```

---

## Development Conventions

### Branches
```
feature/<short-description>
fix/<short-description>
chore/<short-description>
refactor/<short-description>
docs/<short-description>
```

### Commits
```
[type] short description of what and why
```

### PRs
- Title: `[type] short description`
- Body: what changed, why, acceptance criteria checklist, env var changes
- Never merge directly to main — always via PR
- TC14 must approve before 4LOM merges

### API Routes
All cross-repo routes use versioned paths: `/api/v1/...`

---

## Key Decisions Made

**1. Three separate repos**
Services, web, and mobile are independent and communicate only via HTTP APIs.

**2. Hybrid orchestration**
R2D2 is a free orchestrator for intake, then hands off to a structured
pipeline for development (R5D4 -> TC14 -> 4LOM).

**3. No colons in routing signals**
Foundry YAML compact mapping parser breaks on colons inside Power Fx
Find() conditions. Signals are single words: DEVELOP, GITHUBOP, RESOLVED, BLOCKED.

**4. R2D2 has direct GitHub MCP**
R2D2 reads GitHub directly via MCP, not through 4LOM.
4LOM handles write operations in the structured pipeline.

**5. GitHub Actions implement the full pipeline**
Foundry workflows cannot be triggered externally via REST API.
GitHub Actions call each agent via the published endpoint and
implement the pipeline logic in YAML steps.

**6. aml-user-token required**
Published agent endpoints require both Authorization and aml-user-token headers.
Both use the same service principal token for machine-to-machine calls.

**7. Memory tool removed from R2D2**
The memory_search_preview tool with scope {{$userId}} blocks
machine-to-machine calls. Removed from R2D2 for GitHub Actions use.

**8. tool_choice: none for stuck agents**
When R2D2 gets stuck on mcp_approval_request, add tool_choice: none
to force a direct response without tool calls.

**9. Python agents planned**
The agent system is planned for migration from Foundry-hosted agents
to Python scripts in GitHub Actions for better reliability and version control.
Each agent becomes a .py file. Azure OpenAI API called directly via
the openai Python package with AzureOpenAI client.

---

## Azure Resources

| Resource | Value |
|---|---|
| Foundry resource | `nautiagent-resource` |
| Foundry project | `nauti` |
| Project endpoint | `https://nautiagent-resource.services.ai.azure.com/api/projects/nauti` |
| Subscription ID | `d4d67f11-3766-4c12-8966-599f08e759da` |
| Resource group | `nauti` |

---

## Agent Instructions Summary

**R2D2**
Orchestrator. Receives all tasks. Uses GitHub MCP directly for reads.
Calls C3PO as agent tool for business decisions.
Must end every response with DEVELOP / GITHUBOP / RESOLVED / BLOCKED.
Never mentions internal agent names in public GitHub comments.
Never hallucinates GitHub content.

**C3PO**
Yacht domain expert. Requirements alignment.
Must include APPROVED in output when sign-off is complete.
Uses correct maritime terminology. Never approves vague criteria.

**R5D4**
Builds features across all 3 Nautilinkno repos.
Never starts without C3PO sign-off and acceptance criteria.
Never commits directly to main. Never tests own work.
Commits via 4LOM. Produces handoff package for TC14.

**TC14**
Tests against agreed acceptance criteria only.
Must include APPROVED or FAILED in output.
Never writes production code. Never approves broken builds.
All GitHub write operations go via 4LOM.

**4LOM**
Single point of authority for all GitHub write operations in Nautilinkno org.
Always confirm before merging to main or deleting branches.
Never expose secrets. Never operate outside Nautilinkno org.

**esbran4LOM**
Same as 4LOM but scoped to esbran personal account.
Never operates on Nautilinkno repos.
Escalate destructive operations to Espen directly.

---

## Planned Python Agent Structure

```
.github/
  agents/
    r2d2.py
    caretaker.py
    developer.py
    tester.py
    githubagent.py
    orchestrate.py
  workflows/
    issue-to-agents.yml
    comment-to-agents.yml
  requirements.txt
```
