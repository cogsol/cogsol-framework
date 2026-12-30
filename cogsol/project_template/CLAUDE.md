# CogSol project

This is a CogSol Framework project. CogSol is a platform for building AI assistants (agents) that answer from your documents and act through tools. The platform runs them; this project only holds their definitions as Python code.

Your role: edit those definitions and sync them to the CogSol tenant configured in the credentials. There is no local server: agents and tools run in the CogSol cloud (Cognitive API), and documents are stored and searched there (Content API). The same tenant can also be edited from the CogSol portal.

## Layout

```
agents/
  tools.py           # Script tools (Python that runs in CogSol)
  searches.py        # Retrieval tools (search over a data/ retrieval)
  mcp_servers.py     # MCP servers
  mcp_tools.py       # MCP tools exposed to agents
  <agent_slug>/      # One package per agent: agent.py, faqs.py, fixed.py, lessons.py, prompts/
  migrations/        # Generated. .state.json maps local names to remote ids
data/
  <topic>/           # Topic (document folder), can be nested; metadata.py
  formatters.py, ingestion.py, retrievals.py
  migrations/
```

## Workflow

```bash
cogsol-admin credentials-setup              # once per machine
python manage.py startagent MyAgent
python manage.py starttopic my_topic
python manage.py makemigrations             # diff code vs. migration state
python manage.py migrate                    # push to CogSol
python manage.py ingest my_topic path/      # upload documents (--dry-run to preview)
python manage.py chat --agent MyAgent       # test
python manage.py importagent <id>           # pull an agent created in the portal
```

Every command takes `--help`.

## Rules

- Read every operation in the new migration before `migrate`. If it creates, deletes or alters something you did not change, stop and ask.
- Never edit `migrations/.state.json`, `.applied.json` or applied migration files.
- A tool's identity is its class name without the `Tool` suffix. Renaming the class deletes the remote tool and creates a new one.
- Every `BaseTool` class in `agents/tools.py` is uploaded, used or not. Delete the ones you don't need.
- A tool only reaches an agent if it is listed in the agent's `tools` (or `pretools`).
- In text the model reads (prompts, lessons, tool and parameter descriptions) name tools without `Tool`.
- Before writing or debugging a tool's `run()`, load the `cogsol-tool-syntax` skill: tool code runs in a restricted sandbox and plain Python patterns break there.
- Credentials and secrets never go in code. Project `.env` overrides the user-level credentials.
- `migrate` changes the live tenant: confirm with the user before running it.
