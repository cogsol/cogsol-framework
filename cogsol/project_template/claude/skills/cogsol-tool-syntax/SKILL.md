---
name: cogsol-tool-syntax
description: "How CogSol script tools really run, and the patterns that work in them. Load before writing or debugging a tool in agents/tools.py, or with /cogsol-tool-syntax [term]."
---

# Writing CogSol tools

## How a tool runs

`migrate` does not upload your class. It turns it into a flat script:

- Each helper method becomes a top-level function (`self._helper(...)` → `_helper(...)`).
- The body of `run()` becomes top-level code.
- Each parameter becomes `name = params.get('name') if params else None`.
- Every `return X` becomes `response = X`.

CogSol executes that script in a sandbox with separate globals and locals, and the tool's result is whatever `response` holds at the end. Everything below follows from that.

Available names: `chat`, `params`, `data`, `secrets`, `log`, `apps` (Django app registry), `self` (the remote tool record).

## `return` does not stop `run()`

The code after it keeps running and the last `response =` wins. Typical symptom: the tool returns `ok: True` with empty or `None` fields although the calls inside failed.

```python
def run(self, chat=None, data=None, secrets=None, log=None, client: str = ""):
    import requests

    result = None
    if not client:
        result = {"ok": False, "error": "Missing client"}
    if result is None:
        try:
            r = requests.get(f"https://api.example.com/clients/{client}", timeout=30)
            result = {"ok": r.ok, "data": r.json() if r.ok else None, "status": r.status_code}
        except Exception as ex:
            result = {"ok": False, "error": str(ex)}
    return result
```

Single `return` at the end; every early exit is an `if result is None:` block. When iterating over items, keep one entry per item with its own `ok`/`error` so partial failures stay visible.

`return` inside helpers works normally.

## Parameter defaults are ignored

`count: int = 1` arrives as `None` when the model omits it. Apply defaults in the body:

```python
count = int(count) if count is not None else 1
```

## Top-level names are invisible inside functions and comprehensions

Imports and variables from `run()`, and also `chat`, `params`, `data`, `secrets`, `apps`, live in the script's locals. Helpers, comprehensions, generator expressions and lambdas only see globals (`log` is one), so they raise `NameError`.

- Import inside each helper that needs the module, and pass `chat`, `secrets`, `apps` as arguments.
- Helpers cannot call other helpers. Chain them from `run()` and pass results as arguments.
- Use explicit `for` loops instead of comprehensions or generators that reference imports or local variables:

```python
parts = []
for p in path.split("/"):
    parts.append(urllib.parse.quote(p))
encoded = "/".join(parts)
```

## Forbidden imports and builtins

Rejected before running: imports of `os`, `sys`, `importlib`, `subprocess`, `pickle`, `shutil`, `ctypes`, `pathlib`, `http`, `builtins`, `django`, `assistant` (and their submodules), relative imports, and calls to `open`, `eval`, `exec`, `compile`, `globals`, `locals`, `vars`, `input`, `print`, `help`.

Allowed exceptions: `from assistant.services.chat import create_chat, create_chat_parallel, add_message` and `from assistant.services.storage import upload_document`.

| Instead of | Use |
|---|---|
| `os.path.basename(p)` | `p.split("/")[-1]` |
| `os.path.join(a, b)` | `f"{a}/{b}"` |
| `os.environ[k]` | `secrets[k]` |
| `print(x)` | `log.append(x)` |

## Secrets

`secrets` is the tenant's Key Vault, loaded only if the word `secrets` appears in the tool's code (comments count). Tools that don't need it shouldn't mention it: loading takes seconds.

## Calling another tool

```python
Script = apps.get_model("assistant", "Script").objects
token = Script.get(name="GetAccessToken").run(chat, {}).get("response")
```

- Name without the `Tool` suffix. Arguments positional: `run(chat, params_dict)`.
- Returns `{"response": ..., "logs": [...]}`; the result is in `"response"`.
- If the inner tool fails, `response` is the string `"Error executing the tool. ..."`, not an exception. Check the type before using it.

## Calling an MCP tool

```python
MCPTool = apps.get_model("assistant", "MCPTool").objects
try:
    raw = MCPTool.get(name="get_items", server__name="my_server").run(chat, {"project": "X"})
except Exception as ex:
    if type(ex).__name__ == "MCPOAuthRequired":
        result = {"ok": False, "auth_required": True, "error": "Authorization required"}
    else:
        result = {"ok": False, "error": str(ex)}
```

- Filter by `server__name`: tool names are only unique per server.
- Returns plain text (parse JSON yourself), not a dict.
- OAuth uses the current chat user. Inside a script the login prompt never reaches the user: return `auth_required` and tell the agent in its prompt to call any tool of that server directly (that one does trigger the login) and retry.

## Calling another agent

```python
import json
from assistant.services.chat import create_chat

resp = create_chat(31, message="...", timeout=90)   # numeric assistant id (agents/migrations/.state.json)
body = getattr(resp, "data", None) or json.loads(resp.content)
answer = ""
for msg in body.get("messages", []) or []:
    if msg.get("role") == "assistant" and msg.get("content"):
        answer = msg["content"]
```

- Synchronous; status >= 400 on error (504 on timeout).
- The target's `initial_message` comes first: take the last assistant message.
- The target's `max_msg_length` limits the input message length.

## Pretools

- Run on every user message, with an extra LLM call.
- Their result is a tool message in the history, not part of the system prompt.
- A pretool with no parameters is skipped.
- Exceptions become `"Error executing the tool..."`; an OAuth prompt never reaches the user.

## Agent attributes that surprise

- `pregeneration_config`: if not declared, `migrate` sends `"default"`. Declare `pregeneration_config = ""` unless the agent uses pretools.
- Attributes inherited from a parent agent class are not migrated. Redeclare them in the subclass (`response_schema = Parent.response_schema`).
- `response_schema` with `"strict": True` must work for every provider: all properties in `required`, `additionalProperties: false` on every object, no `oneOf`/`not`/`if`/`const`/`min*`/`max*`/`uniqueItems` (use `anyOf` and `enum`).
