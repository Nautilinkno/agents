# Claude Code Prompt — Create Nautilinkno Agents and Workflow in Azure AI Foundry

Use this prompt with Claude Code from the root of any Nautilinkno repo,
or from a dedicated `nautilinkno-agents` repo.

---

## Prerequisites

Before running this prompt, make sure you have:
1. Azure CLI installed and logged in: `az login`
2. Python 3.10+ installed
3. The following environment variables set:

```bash
export FOUNDRY_PROJECT_ENDPOINT="https://nautiagent-resource.services.ai.azure.com/api/projects/nauti"
export AZURE_TENANT_ID="<your tenant id>"
export AZURE_CLIENT_ID="<your service principal client id>"
export AZURE_CLIENT_SECRET="<your service principal client secret>"
```

---

## The Prompt

Copy and paste this into Claude Code:

```
Read CLAUDE.md for full project context before doing anything.

Your task is to create or recreate all Nautilinkno agents and the nautiflow
workflow in Azure AI Foundry using the Azure AI Projects SDK and the
agent instruction files in the agents/ folder.

Do the following in order:

STEP 1 — Install dependencies
Install the required Python packages:
  pip install azure-ai-projects azure-identity openai

STEP 2 — Read all agent instruction files
Read the contents of each file in agents/:
  - agents/r2d2.md
  - agents/c3po.md
  - agents/r5d4.md
  - agents/tc14.md
  - agents/4lom.md
  - agents/esbran-githubagent.md

STEP 3 — Create or update each agent in Foundry
For each agent, use the Azure AI Projects SDK to create or update the agent
in the Foundry project at FOUNDRY_PROJECT_ENDPOINT.

Use this Python pattern:

```python
import os
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

client = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
    allow_preview=True
)

# Read instruction file
with open("agents/r2d2.md", "r") as f:
    instructions = f.read()

# Create or update agent
agent = client.agents.create_agent(
    model="gpt-5",
    name="R2D2",
    instructions=instructions,
    tools=[
        {"type": "web_search_preview"},
        {
            "type": "mcp",
            "server_label": "GitHub",
            "server_url": "https://api.githubcopilot.com/mcp",
            "require_approval": "never",
            "project_connection_id": "GitHub"
        }
    ]
)
print(f"Created agent: {agent.name} — ID: {agent.id}")
```

Create all agents with these models and tools:

| Agent file | Foundry name | Model | Tools |
|---|---|---|---|
| r2d2.md | R2D2 | gpt-5 | web_search_preview, GitHub MCP (require_approval: never) |
| caretaker.md | C3PO | gpt-4.1 | web_search_preview |
| developer.md | R5D4 | gpt-5 | web_search_preview, GitHub MCP, code_interpreter |
| tester.md | TC14 | gpt-4.1 | web_search_preview |
| githubagent.md | 4LOM | gpt-5 | web_search_preview, GitHub MCP (require_approval: never) |
| esbran-githubagent.md | esbran4LOM | gpt-4.1 | web_search_preview, GitHub MCP |

STEP 4 — Create or update the nautiflow workflow
Read the workflow YAML from workflow/nautiflow.yaml and create or update
the workflow agent in Foundry.

Use this Python pattern:

```python
with open("workflow/nautiflow.yaml", "r") as f:
    workflow_yaml = f.read()

workflow = client.agents.create_agent(
    name="nautiflow",
    definition={
        "kind": "workflow",
        "workflow": workflow_yaml
    }
)
print(f"Created workflow: {workflow.name}")
```

STEP 5 — Verify all agents exist
List all agents in the project and confirm that R2D2, C3PO, R5D4,
TC14, 4LOM, esbran4LOM, and nautiflow are all present.

```python
agents = client.agents.list_agents()
for agent in agents.data:
    print(f"  {agent.name} — {agent.id}")
```

STEP 6 — Save agent IDs to a file
Write a file called agents/agent-ids.json with the name and ID of each
created agent. This file is used by the GitHub Actions to reference agents.

```json
{
  "R2D2": "agent-id-here",
  "C3PO": "agent-id-here",
  "R5D4": "agent-id-here",
  "TC14": "agent-id-here",
  "4LOM": "agent-id-here",
  "esbran4LOM": "agent-id-here",
  "nautiflow": "agent-id-here"
}
```

STEP 7 — Commit everything to GitHub
Use the GitHub CLI or git commands to:
1. Stage all changes including agent-ids.json
2. Commit with message: [chore] recreate Foundry agents from source files
3. Push to main

If any step fails, stop and report the exact error before continuing.
```

---

## What this creates in Foundry

After running the prompt, you will have:

```
Azure AI Foundry — nauti project
  Agents:
    R2D2              gpt-5    orchestrator with GitHub MCP
    C3PO         gpt-4.1  business agent
    R5D4         gpt-5    developer agent with GitHub MCP + code interpreter
    TC14            gpt-4.1  QA agent
    4LOM       gpt-5    GitHub write operations with GitHub MCP
    esbran4LOM gpt-4.1  esbran account GitHub operations
    nautiflow         workflow  hybrid orchestration workflow
```

---

## Re-running after changes

If you update an agent instruction file (e.g. r2d2.md), re-run the prompt
and Claude Code will update only the changed agents. The prompt checks for
existing agents by name and updates them rather than creating duplicates.

If you update the workflow YAML (workflow/nautiflow.yaml), re-run the prompt
and Claude Code will update the nautiflow workflow definition.

---

## File structure this prompt expects

```
nautilinkno-agents/          (or root of any Nautilinkno repo)
  CLAUDE.md                  project context for Claude Code
  agents/
    r2d2.md
    caretaker.md
    developer.md
    tester.md
    githubagent.md
    esbran-githubagent.md
    agent-ids.json           (created by this prompt, do not edit manually)
  workflow/
    nautiflow.yaml
  .github/
    workflows/
      issue-to-r2d2.yml
      comment-to-r2d2.yml
```
