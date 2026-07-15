# AI-First CRM — HCP Module: Log Interaction Screen

An AI-first Log Interaction screen for pharma/med-device field reps. Reps
can log an HCP interaction either through a **structured form** or a
**conversational chat interface** backed by a **LangGraph** agent running on
**Groq** LLMs (`gemma2-9b-it` primary, `llama-3.3-70b-versatile` fallback).

See [`docs/architecture.md`](docs/architecture.md) for the full write-up of
the agent's role and its six tools (`log_interaction`, `edit_interaction`,
`get_hcp_context`, `schedule_follow_up`, `check_compliance`,
`suggest_talking_points`).

## Stack

| Layer      | Tech                                              |
|------------|----------------------------------------------------|
| Frontend   | React + Redux Toolkit, Google Inter font           |
| Backend    | Python, FastAPI                                    |
| AI Agent   | LangGraph (+ LangChain tool-calling)               |
| LLMs       | Groq — `gemma2-9b-it` (primary), `llama-3.3-70b-versatile` (fallback) |
| Database   | PostgreSQL or MySQL (SQLAlchemy ORM, works with either) |

## Project layout

```
hcp-crm/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app entrypoint
│   │   ├── config.py          # env-driven settings
│   │   ├── database.py        # SQLAlchemy engine/session
│   │   ├── models.py          # HCP, Interaction, ChatSession tables
│   │   ├── schemas.py         # Pydantic request/response models
│   │   ├── routers/
│   │   │   ├── interactions.py  # structured-form REST CRUD
│   │   │   ├── chat.py          # conversational path -> LangGraph agent
│   │   │   └── hcps.py          # HCP search for the form's dropdown
│   │   └── agent/
│   │       ├── llm.py         # Groq model wrappers
│   │       ├── tools.py       # the 6 LangGraph tools
│   │       ├── state.py       # agent graph state schema
│   │       └── graph.py       # StateGraph wiring (agent <-> tools loop)
│   ├── seed_data.py           # inserts a few demo HCPs
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── LogInteractionScreen.jsx  # form/chat toggle
│   │   │   ├── StructuredForm.jsx
│   │   │   └── ChatInterface.jsx
│   │   ├── store/              # Redux slices (interaction, chat)
│   │   └── api/api.js          # axios client
│   └── package.json
└── docs/
    └── architecture.md         # agent role + tool spec (write-up)
```

## Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 14+ **or** MySQL 8+
- A Groq API key — create one at https://console.groq.com/

## Backend setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# edit .env:
#   GROQ_API_KEY=<your key>
#   DATABASE_URL=postgresql+psycopg2://hcp_user:hcp_pass@localhost:5432/hcp_crm
#   (or the mysql+pymysql:// URL, commented in .env.example)
```

Create the database (Postgres example):

```bash
createdb hcp_crm
# or, in psql:
# CREATE DATABASE hcp_crm;
```

Run the API (tables are auto-created on startup via SQLAlchemy metadata):

```bash
uvicorn app.main:app --reload --port 8000
```

Seed a few demo HCPs so the UI has something to search:

```bash
python seed_data.py
```

API docs (Swagger UI) will be at `http://localhost:8000/docs`.

## Frontend setup

```bash
cd frontend
npm install
cp .env.example .env
# REACT_APP_API_BASE_URL=http://localhost:8000
npm start
```

Opens at `http://localhost:3000`.

## Using the app

1. **Structured Form tab** — pick an HCP, fill in interaction details,
   submit. Writes directly to the database, no LLM involved.
2. **Chat with AI Assistant tab** — type naturally, e.g.:
   > "Just wrapped up a visit with Dr. Ananya Rao. Discussed CardioMax
   > dosing for her elderly patients, she seemed positive. Dropped off 4
   > samples and the new clinical summary leaflet. She wants updated
   > efficacy data before our next meeting."

   The agent will resolve the HCP, extract structured fields (topics,
   sentiment, samples, materials, follow-up), run a compliance check, save
   the interaction via the `log_interaction` tool, and reply confirming
   what was logged. Say things like "actually change the sample count to 6"
   in the same thread to trigger `edit_interaction` instead of a duplicate
   record.

## Switching between Postgres and MySQL

The backend is database-agnostic via SQLAlchemy. Just change `DATABASE_URL`
in `.env`:

- Postgres: `postgresql+psycopg2://user:pass@host:5432/dbname`
- MySQL: `mysql+pymysql://user:pass@host:3306/dbname`

## Notes / production considerations

- `MemorySaver` is used as the LangGraph checkpointer for simplicity — it
  keeps chat state in-process memory. For multi-worker deployments, swap in
  a persistent checkpointer (Postgres/Redis) so conversation state survives
  restarts and is shared across workers.
- Auth is simplified to a hardcoded `rep_id` (`rep-demo-001`) on the
  frontend; in production this would come from an authenticated session.
- `check_compliance` uses simple hardcoded rules as a placeholder for a real
  regulatory/compliance rules service.
