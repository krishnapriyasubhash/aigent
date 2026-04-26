# ActionPulse

> **Teams & Email → AI Task Extractor → Microsoft To Do**

ActionPulse is a LangGraph-powered application that reads your Microsoft Teams channel messages and high-importance emails, uses an LLM to extract action items, and automatically creates them as tasks in **Microsoft To Do** — with a UI to view, complete, snooze, and delete tasks.

---

## Architecture

```
[Teams messages]  ──┐
                    ├── fetch_messages_node
[Important emails] ─┘          │
                         extract_tasks_node  (LLM / Azure OpenAI)
                                │
                      create_todo_tasks_node  (Microsoft Graph API)
                                │
                          summarize_node  (LLM)
```

**Stack:** FastAPI · LangGraph · AzureChatOpenAI · Microsoft Graph API · Vanilla JS UI

---

## Authentication

No app registration or secrets needed.
The app uses your **Azure CLI** session for Microsoft Graph API access.

```bash
# Already logged in? Verify with:
az account show

# Not logged in?
az login
```

Azure OpenAI credentials are in `.env` (already configured).

---

## Run

```bash
cd c:\KrishnapriyaMS_InvoiceProcessor

# Install dependencies (first time only)
pip install -r action-pulse/requirements.txt

# Start server on port 8001 (so it doesn't conflict with DevPulse on 8000)
python -m uvicorn app.main:app --reload --port 8001 --app-dir 
```

Open: http://localhost:8001

API docs: http://localhost:8001/docs

---

## Project Structure

```
action-pulse/
├── .env                         # Azure OpenAI credentials (already filled)
├── requirements.txt
├── test_api.http                # REST test file
└── app/
    ├── config.py                # Settings ✅ DONE
    ├── main.py                  # FastAPI endpoints ✅ DONE
    ├── agent/
    │   ├── state.py             # TypedDict state ✅ DONE
    │   ├── prompts.py           # LLM prompts ✅ DONE
    │   ├── nodes.py             # ⚙️ TODO: extract_tasks, create_todo_tasks, summarize
    │   └── graph.py             # ⚙️ TODO: wire the 4 nodes into StateGraph
    ├── graph_api/
    │   └── ms_client.py         # Microsoft Graph API client ✅ DONE
    ├── models/
    │   └── action.py            # Pydantic models ✅ DONE
    └── static/
        └── index.html           # UI ✅ DONE
```

---

## What's DONE vs TODO

| File | Status | What to do |
|------|--------|-----------|
| `app/config.py` | ✅ Done | — |
| `app/main.py` | ✅ Done | — |
| `app/graph_api/ms_client.py` | ✅ Done | — |
| `app/models/action.py` | ✅ Done | — |
| `app/agent/state.py` | ✅ Done | — |
| `app/agent/prompts.py` | ✅ Done | — |
| `app/static/index.html` | ✅ Done | — |
| `app/agent/nodes.py` | ⚙️ TODO | Implement 3 nodes (hints are in the file) |
| `app/agent/graph.py` | ⚙️ TODO | Wire 4 nodes into StateGraph (hint in file) |

---

## API Reference

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/teams` | List joined Teams |
| `GET` | `/api/teams/{id}/channels` | List channels in a team |
| `POST` | `/api/scan` | Run LangGraph pipeline (scan + extract + create) |
| `GET` | `/api/tasks` | List ActionPulse To Do tasks |
| `PATCH` | `/api/tasks/{id}/complete` | Mark task as completed |
| `PATCH` | `/api/tasks/{id}/snooze` | Push due date by N days |
| `DELETE` | `/api/tasks/{id}` | Delete task permanently |
