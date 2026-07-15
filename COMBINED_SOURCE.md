# AI-First HCP CRM — Full Source (Single File)

Everything from the repo in one place, in logical read order: docs -> backend -> frontend.

Each section header shows the original file path — this is the same code as the GitHub repo / zip, just concatenated for easy reading.


---


## Contents

- [README.md](#readmemd)
- [docs/architecture.md](#docsarchitecturemd)
- [backend/requirements.txt](#backendrequirementstxt)
- [backend/.env.example](#backendenvexample)
- [backend/app/config.py](#backendappconfigpy)
- [backend/app/database.py](#backendappdatabasepy)
- [backend/app/models.py](#backendappmodelspy)
- [backend/app/schemas.py](#backendappschemaspy)
- [backend/app/agent/llm.py](#backendappagentllmpy)
- [backend/app/agent/tools.py](#backendappagenttoolspy)
- [backend/app/agent/state.py](#backendappagentstatepy)
- [backend/app/agent/graph.py](#backendappagentgraphpy)
- [backend/app/routers/hcps.py](#backendapproutershcpspy)
- [backend/app/routers/interactions.py](#backendapproutersinteractionspy)
- [backend/app/routers/chat.py](#backendapprouterschatpy)
- [backend/app/main.py](#backendappmainpy)
- [backend/seed_data.py](#backendseed-datapy)
- [frontend/package.json](#frontendpackagejson)
- [frontend/.env.example](#frontendenvexample)
- [frontend/public/index.html](#frontendpublicindexhtml)
- [frontend/src/index.css](#frontendsrcindexcss)
- [frontend/src/index.js](#frontendsrcindexjs)
- [frontend/src/store/store.js](#frontendsrcstorestorejs)
- [frontend/src/store/interactionSlice.js](#frontendsrcstoreinteractionslicejs)
- [frontend/src/store/chatSlice.js](#frontendsrcstorechatslicejs)
- [frontend/src/api/api.js](#frontendsrcapiapijs)
- [frontend/src/App.jsx](#frontendsrcappjsx)
- [frontend/src/components/LogInteractionScreen.jsx](#frontendsrccomponentsloginteractionscreenjsx)
- [frontend/src/components/StructuredForm.jsx](#frontendsrccomponentsstructuredformjsx)
- [frontend/src/components/ChatInterface.jsx](#frontendsrccomponentschatinterfacejsx)

---


## `README.md`

````markdown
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

````


## `docs/architecture.md`

````markdown
# AI-First HCP CRM — Log Interaction: Architecture & Agent Design

## 1. The Log Interaction Screen

Field reps can log an HCP interaction two ways, toggled from one screen:

- **Structured Form** — a traditional form (HCP, interaction type, duration,
  topics, sentiment, samples, materials, follow-up, notes). Writes straight
  to the `interactions` table via a plain REST endpoint. No LLM involved on
  this path — it's the fallback for reps who prefer a form or have a
  duplicate-checking / low-connectivity need for a deterministic UI.
- **Chat with AI Assistant** — a conversational box where the rep just
  describes what happened in their own words ("Just saw Dr. Rao, discussed
  CardioMax dosing, dropped 4 samples, she wants updated efficacy data").
  This path is backed by the LangGraph agent described below, which extracts
  structure from free text and writes the *same* `interactions` table, tagged
  `channel_source = "chat"`.

Both paths converge on one data model, so reporting/analytics don't need to
know how a record was captured.

## 2. Role of the LangGraph Agent

The agent is the orchestration layer behind the chat path. It is **not** a
free-floating chatbot — its only way to affect the system is by calling a
fixed set of tools, so every write is schema-validated and auditable. Its
responsibilities:

1. **Disambiguate the HCP** — resolve a name mentioned in conversation to a
   specific HCP record (`get_hcp_context`), asking the rep to clarify if
   there's ambiguity or no match.
2. **Elicit missing required information** conversationally rather than via
   a rigid checklist — it only asks about fields it genuinely can't infer
   (e.g. interaction type, if the rep didn't say "call" vs "visit").
3. **Extract structure from unstructured input** — turn free text into
   topics, sentiment, samples, materials, and a concise summary using the
   LLM (see `log_interaction` below).
4. **Enforce a compliance check before committing** any record with sample
   drops or clinical claims language.
5. **Persist the interaction**, or **amend an existing one** if the rep is
   correcting something already logged in the same or an earlier session.
6. **Proactively suggest next steps** (follow-ups, talking points for next
   visit) so the rep leaves the conversation with more than just a saved
   record.

The agent runs as a small ReAct-style loop built with `StateGraph`: an
`agent` node (LLM + bound tools) decides whether to respond in plain text or
call a tool; a `tools` node (`ToolNode`) executes any requested tool calls
and feeds results back to the `agent` node; this repeats until the model
responds without further tool calls for that turn. Conversation state is
checkpointed per `thread_id` (one thread = one in-progress logging
conversation) using LangGraph's checkpointer, so the agent has memory across
turns within a session — e.g. it already knows which HCP was confirmed two
messages ago.

**Models (Groq):**
- **Primary — `gemma2-9b-it`**: drives the conversational loop and the
  entity-extraction/summarization calls inside `log_interaction` /
  `edit_interaction`. Chosen for low latency, since reps are interacting in
  near real time between appointments.
- **Fallback — `llama-3.3-70b-versatile`**: invoked when `gemma2-9b-it`
  returns malformed JSON from an extraction prompt, or when a task benefits
  from stronger reasoning (e.g. a long, multi-topic interaction dump that's
  hard to parse cleanly).

## 3. Tools

All tools live in `backend/app/agent/tools.py` and are LangChain `@tool`
functions with typed Pydantic argument schemas, built per-request via
`build_tools(db, rep_id)` so they close over a scoped DB session and the
identity of the acting rep.

### 3.1 `log_interaction` (required)
**Purpose:** Create a new interaction record from the rep's free-text/chat
input.
**How it captures data:**
1. Resolves `hcp_name_or_id` to an `HCP` row (exact id or fuzzy name match).
2. Sends `raw_notes` to the LLM with a strict JSON-output prompt asking for:
   `key_takeaways` (2–3 sentence summary), `topics_discussed`, `sentiment`,
   `samples_dropped` (`[{product, quantity}]`), `materials_shared`,
   `follow_up_required`, `follow_up_notes`.
3. If the primary model's output fails to parse as JSON, retries once on the
   fallback model; if that also fails, degrades gracefully (stores the raw
   notes truncated as the takeaway rather than losing the interaction).
4. Persists an `Interaction` row with both the structured fields and the
   original `raw_notes` + full `entities_extracted` blob (so nothing the rep
   said is ever discarded, even if extraction is imperfect).
5. Returns the new interaction id and summary so the agent can reference it
   later in the same conversation (e.g. for a follow-up edit).

### 3.2 `edit_interaction` (required)
**Purpose:** Modify a previously logged interaction (from this session or an
earlier one, by id).
**How it works:**
- Accepts a partial `field_updates` dict — only fields the rep actually
  wants to change are touched; everything else is preserved.
- If the rep amends `raw_notes` without also explicitly supplying new
  derived fields, the tool **re-runs entity extraction** on the updated text
  so `key_takeaways` / `topics_discussed` / `sentiment` stay consistent
  rather than silently going stale.
- If a `correction_reason` is given, it's appended as a timestamped audit
  note rather than overwriting history, preserving a lightweight audit
  trail (important in a regulated pharma context).
- Updates `updated_at` and commits.

### 3.3 `get_hcp_context`
Looks up an HCP's profile (specialty, institution, tier, territory) and
their most recent interactions. Used at conversation start to disambiguate
which HCP the rep means and to ground the agent's follow-up questions in
real history ("last time you mentioned dosing concerns — did that come up
again today?").

### 3.4 `schedule_follow_up`
Flags an interaction as needing follow-up with notes and an optional due
date. In this reference implementation it writes onto the interaction
record; in a production system it would also push a task into the rep's
CRM task queue / calendar.

### 3.5 `check_compliance`
Screens notes and sample quantities against basic policy rules (per-visit
sample limits, restricted/off-label language) **before** a record is saved.
If flags are returned, the agent is instructed (via its system prompt) to
surface them to the rep and get confirmation/correction rather than saving
silently.

### 3.6 `suggest_talking_points` (bonus / 6th tool)
Given an HCP's recent interaction history, asks the LLM for 2–3 concrete
talking points for the rep's *next* visit — a proactive value-add offered
after a record is successfully logged.

## 4. Data Model (summary)

- `hcps` — HCP master data (name, specialty, institution, territory, tier).
- `interactions` — one row per logged interaction, `channel_source` marks
  whether it came from the form or the chat agent; `entities_extracted`
  stores the full LLM extraction blob for traceability.
- `chat_sessions` — optional persistence of chat transcripts/drafts outside
  of the LangGraph checkpointer, useful for analytics on the conversational
  flow itself (not required for the agent to function, since LangGraph's own
  checkpointer already gives it turn-to-turn memory).

````


## `backend/requirements.txt`

```text
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pymysql==1.1.1
pydantic==2.9.2
pydantic-settings==2.5.2
python-dotenv==1.0.1
langgraph==0.2.28
langchain-core==0.3.6
langchain-groq==0.2.0
groq==0.11.0
alembic==1.13.3
python-multipart==0.0.9

```


## `backend/.env.example`

```bash
# Groq API
GROQ_API_KEY=your_groq_api_key_here
GROQ_PRIMARY_MODEL=gemma2-9b-it
GROQ_FALLBACK_MODEL=llama-3.3-70b-versatile

# Database — Postgres example (MySQL also supported, see README)
DATABASE_URL=postgresql+psycopg2://hcp_user:hcp_pass@localhost:5432/hcp_crm
# DATABASE_URL=mysql+pymysql://hcp_user:hcp_pass@localhost:3306/hcp_crm

# App
ENV=development
CORS_ORIGINS=http://localhost:3000

```


## `backend/app/config.py`

```python
from pydantic_settings import BaseSettings
from typing import List


class Settings(BaseSettings):
    groq_api_key: str = ""
    groq_primary_model: str = "gemma2-9b-it"
    groq_fallback_model: str = "llama-3.3-70b-versatile"

    database_url: str = "postgresql+psycopg2://hcp_user:hcp_pass@localhost:5432/hcp_crm"

    env: str = "development"
    cors_origins: str = "http://localhost:3000"

    class Config:
        env_file = ".env"

    @property
    def cors_origin_list(self) -> List[str]:
        return [o.strip() for o in self.cors_origins.split(",") if o.strip()]


settings = Settings()

```


## `backend/app/database.py`

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

from app.config import settings

engine = create_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

```


## `backend/app/models.py`

```python
import uuid
import datetime as dt

from sqlalchemy import Column, String, Text, DateTime, ForeignKey, Enum, JSON, Float
from sqlalchemy.orm import relationship

from app.database import Base


def gen_uuid():
    return str(uuid.uuid4())


class HCP(Base):
    """Healthcare Professional master record."""
    __tablename__ = "hcps"

    id = Column(String(36), primary_key=True, default=gen_uuid)
    name = Column(String(255), nullable=False)
    specialty = Column(String(255))
    institution = Column(String(255))
    territory = Column(String(120))
    tier = Column(String(20))  # e.g. A / B / C — call-frequency tier
    email = Column(String(255))
    phone = Column(String(50))
    created_at = Column(DateTime, default=dt.datetime.utcnow)

    interactions = relationship("Interaction", back_populates="hcp", cascade="all, delete-orphan")


class Interaction(Base):
    """A single logged interaction (call, visit, email, event) with an HCP."""
    __tablename__ = "interactions"

    id = Column(String(36), primary_key=True, default=gen_uuid)
    hcp_id = Column(String(36), ForeignKey("hcps.id"), nullable=False)
    rep_id = Column(String(120), nullable=False)  # field rep user id (from auth, simplified here)

    interaction_type = Column(Enum("visit", "call", "email", "event", "virtual", name="interaction_type"))
    channel_source = Column(Enum("structured_form", "chat", name="channel_source"), default="structured_form")

    interaction_date = Column(DateTime, default=dt.datetime.utcnow)
    duration_minutes = Column(Float, nullable=True)

    topics_discussed = Column(JSON)      # list[str] — products / topics
    sentiment = Column(String(20))       # positive / neutral / negative
    key_takeaways = Column(Text)         # LLM-generated summary
    samples_dropped = Column(JSON)       # list[{product, quantity}]
    materials_shared = Column(JSON)      # list[str]
    follow_up_required = Column(String(5), default="false")
    follow_up_notes = Column(Text)

    raw_notes = Column(Text)             # original free-text / chat transcript
    entities_extracted = Column(JSON)    # structured entities pulled by LLM (products, dates, commitments)

    created_at = Column(DateTime, default=dt.datetime.utcnow)
    updated_at = Column(DateTime, default=dt.datetime.utcnow, onupdate=dt.datetime.utcnow)

    hcp = relationship("HCP", back_populates="interactions")


class ChatSession(Base):
    """Persists conversational Log Interaction sessions so the LangGraph agent has memory per thread."""
    __tablename__ = "chat_sessions"

    id = Column(String(36), primary_key=True, default=gen_uuid)
    rep_id = Column(String(120), nullable=False)
    thread_id = Column(String(64), nullable=False)  # LangGraph checkpoint thread id
    messages = Column(JSON, default=list)            # [{role, content, ts}]
    draft_interaction = Column(JSON, default=dict)    # partially-filled interaction state
    status = Column(Enum("in_progress", "completed", "abandoned", name="chat_status"), default="in_progress")
    created_at = Column(DateTime, default=dt.datetime.utcnow)
    updated_at = Column(DateTime, default=dt.datetime.utcnow, onupdate=dt.datetime.utcnow)

```


## `backend/app/schemas.py`

```python
from typing import Optional, List, Dict, Any
from pydantic import BaseModel


class SampleDrop(BaseModel):
    product: str
    quantity: int


class InteractionBase(BaseModel):
    hcp_id: str
    rep_id: str
    interaction_type: str
    channel_source: str = "structured_form"
    duration_minutes: Optional[float] = None
    topics_discussed: List[str] = []
    sentiment: Optional[str] = None
    key_takeaways: Optional[str] = None
    samples_dropped: List[SampleDrop] = []
    materials_shared: List[str] = []
    follow_up_required: bool = False
    follow_up_notes: Optional[str] = None
    raw_notes: Optional[str] = None


class InteractionCreate(InteractionBase):
    pass


class InteractionUpdate(BaseModel):
    interaction_type: Optional[str] = None
    duration_minutes: Optional[float] = None
    topics_discussed: Optional[List[str]] = None
    sentiment: Optional[str] = None
    key_takeaways: Optional[str] = None
    samples_dropped: Optional[List[SampleDrop]] = None
    materials_shared: Optional[List[str]] = None
    follow_up_required: Optional[bool] = None
    follow_up_notes: Optional[str] = None
    raw_notes: Optional[str] = None


class InteractionOut(InteractionBase):
    id: str
    entities_extracted: Optional[Dict[str, Any]] = None

    class Config:
        from_attributes = True


class ChatTurnRequest(BaseModel):
    thread_id: str
    rep_id: str
    message: str
    hcp_id: Optional[str] = None  # optional hint if already known


class ChatTurnResponse(BaseModel):
    thread_id: str
    reply: str
    draft_interaction: Dict[str, Any]
    is_complete: bool
    saved_interaction_id: Optional[str] = None

```


## `backend/app/agent/llm.py`

```python
"""
Thin wrapper around Groq-hosted LLMs via langchain-groq.

Primary model: gemma2-9b-it  -> fast, cheap, used for the conversational
agent loop, entity extraction and interaction summarization.

Fallback model: llama-3.3-70b-versatile -> used when a task needs stronger
reasoning (e.g. resolving an ambiguous / long multi-turn interaction dump
into structured fields, or when gemma2-9b-it returns malformed JSON).
"""
from langchain_groq import ChatGroq

from app.config import settings


def get_primary_llm(temperature: float = 0.2):
    return ChatGroq(
        api_key=settings.groq_api_key,
        model=settings.groq_primary_model,
        temperature=temperature,
    )


def get_fallback_llm(temperature: float = 0.1):
    return ChatGroq(
        api_key=settings.groq_api_key,
        model=settings.groq_fallback_model,
        temperature=temperature,
    )

```


## `backend/app/agent/tools.py`

```python
"""
Tools available to the HCP Interaction LangGraph agent.

Each tool is a plain Python function wrapped with LangChain's @tool decorator
so the agent (running on Groq's gemma2-9b-it, with llama-3.3-70b-versatile as
a fallback for harder extraction) can call it via native tool-calling.

Tools are built by `build_tools(db, rep_id)` so each one closes over a
request-scoped SQLAlchemy session and the identity of the field rep driving
the conversation — the agent itself never sees raw DB credentials.
"""
import json
import datetime as dt
from typing import List, Optional

from langchain_core.tools import tool
from pydantic import BaseModel, Field
from sqlalchemy.orm import Session

from app.models import HCP, Interaction
from app.agent.llm import get_primary_llm, get_fallback_llm

# Simple compliance guardrails — in production these would be sourced from a
# regulatory/compliance service, not hardcoded.
MAX_SAMPLE_UNITS_PER_VISIT = 10
RESTRICTED_KEYWORDS = ["off-label", "guaranteed cure", "unapproved use"]


# --------------------------------------------------------------------------
# Tool 1: Log Interaction
# --------------------------------------------------------------------------
class LogInteractionInput(BaseModel):
    hcp_name_or_id: str = Field(..., description="HCP's name or existing HCP id mentioned by the rep")
    interaction_type: str = Field(..., description="One of: visit, call, email, event, virtual")
    raw_notes: str = Field(..., description="Free-text notes / chat transcript describing what happened")
    duration_minutes: Optional[float] = Field(None, description="Length of the interaction in minutes, if known")


def build_log_interaction_tool(db: Session, rep_id: str):
    @tool("log_interaction", args_schema=LogInteractionInput)
    def log_interaction(hcp_name_or_id: str, interaction_type: str, raw_notes: str,
                         duration_minutes: Optional[float] = None) -> str:
        """
        Create a new logged HCP interaction. Uses the LLM to summarize the
        rep's free-text/chat notes into key takeaways, extract structured
        entities (products discussed, samples dropped, materials shared,
        commitments/follow-ups, sentiment), then persists the record.
        Returns the created interaction as JSON, including its id, so the
        agent can reference it later (e.g. for edits).
        """
        hcp = (
            db.query(HCP).filter(HCP.id == hcp_name_or_id).first()
            or db.query(HCP).filter(HCP.name.ilike(f"%{hcp_name_or_id}%")).first()
        )
        if not hcp:
            return json.dumps({
                "error": "hcp_not_found",
                "message": f"No HCP matching '{hcp_name_or_id}' found. Ask the rep to confirm the HCP's full name."
            })

        extracted = _extract_entities(raw_notes)

        interaction = Interaction(
            hcp_id=hcp.id,
            rep_id=rep_id,
            interaction_type=interaction_type,
            channel_source="chat",
            duration_minutes=duration_minutes,
            topics_discussed=extracted.get("topics_discussed", []),
            sentiment=extracted.get("sentiment", "neutral"),
            key_takeaways=extracted.get("key_takeaways", ""),
            samples_dropped=extracted.get("samples_dropped", []),
            materials_shared=extracted.get("materials_shared", []),
            follow_up_required="true" if extracted.get("follow_up_required") else "false",
            follow_up_notes=extracted.get("follow_up_notes", ""),
            raw_notes=raw_notes,
            entities_extracted=extracted,
        )
        db.add(interaction)
        db.commit()
        db.refresh(interaction)

        return json.dumps({
            "status": "logged",
            "interaction_id": interaction.id,
            "hcp_name": hcp.name,
            "summary": interaction.key_takeaways,
            "extracted": extracted,
        })

    return log_interaction


def _extract_entities(raw_notes: str) -> dict:
    """LLM-backed summarization + structured entity extraction from free text."""
    prompt = f"""You are a life-sciences CRM assistant. Read the field rep's notes
about an interaction with a healthcare professional (HCP) and return ONLY a
JSON object (no prose, no markdown fences) with this exact shape:

{{
  "key_takeaways": "2-3 sentence summary",
  "topics_discussed": ["product or topic", "..."],
  "sentiment": "positive" | "neutral" | "negative",
  "samples_dropped": [{{"product": "...", "quantity": 0}}],
  "materials_shared": ["..."],
  "follow_up_required": true | false,
  "follow_up_notes": "what needs to happen next, or empty string"
}}

Rep notes:
\"\"\"{raw_notes}\"\"\"
"""
    llm = get_primary_llm(temperature=0.1)
    try:
        resp = llm.invoke(prompt)
        return json.loads(_strip_json_fences(resp.content))
    except Exception:
        # Escalate to the stronger fallback model if the small model produced
        # malformed JSON or otherwise failed.
        llm = get_fallback_llm(temperature=0.1)
        resp = llm.invoke(prompt)
        try:
            return json.loads(_strip_json_fences(resp.content))
        except Exception:
            return {
                "key_takeaways": raw_notes[:280],
                "topics_discussed": [],
                "sentiment": "neutral",
                "samples_dropped": [],
                "materials_shared": [],
                "follow_up_required": False,
                "follow_up_notes": "",
            }


def _strip_json_fences(text: str) -> str:
    t = text.strip()
    if t.startswith("```"):
        t = t.strip("`")
        if t.lower().startswith("json"):
            t = t[4:]
    return t.strip()


# --------------------------------------------------------------------------
# Tool 2: Edit Interaction
# --------------------------------------------------------------------------
class EditInteractionInput(BaseModel):
    interaction_id: str = Field(..., description="Id of the previously logged interaction to modify")
    field_updates: dict = Field(
        ...,
        description=("Partial fields to update, e.g. "
                      '{"key_takeaways": "...", "samples_dropped": [{"product":"DrugX","quantity":5}]}')
    )
    correction_reason: Optional[str] = Field(None, description="Why the rep is amending the record (for audit trail)")


def build_edit_interaction_tool(db: Session, rep_id: str):
    @tool("edit_interaction", args_schema=EditInteractionInput)
    def edit_interaction(interaction_id: str, field_updates: dict, correction_reason: Optional[str] = None) -> str:
        """
        Modify a previously logged interaction. Only the fields present in
        field_updates are changed; everything else is left untouched. If the
        rep is correcting free text (e.g. raw_notes), the tool re-runs entity
        extraction so summary/derived fields stay consistent with the new
        text. Every edit is timestamped (updated_at) and, if a reason is
        given, appended to key_takeaways as an audit note rather than
        silently overwritten.
        """
        interaction = db.query(Interaction).filter(Interaction.id == interaction_id).first()
        if not interaction:
            return json.dumps({"error": "not_found", "message": f"No interaction with id {interaction_id}"})

        allowed = {
            "interaction_type", "duration_minutes", "topics_discussed", "sentiment",
            "key_takeaways", "samples_dropped", "materials_shared",
            "follow_up_required", "follow_up_notes", "raw_notes",
        }
        for field, value in field_updates.items():
            if field not in allowed:
                continue
            if field == "follow_up_required":
                value = "true" if value else "false"
            setattr(interaction, field, value)

        # If raw notes changed, re-derive the structured fields unless the
        # rep explicitly overrode them in the same call.
        if "raw_notes" in field_updates and not {"key_takeaways", "topics_discussed"} & field_updates.keys():
            extracted = _extract_entities(interaction.raw_notes)
            interaction.key_takeaways = extracted.get("key_takeaways", interaction.key_takeaways)
            interaction.topics_discussed = extracted.get("topics_discussed", interaction.topics_discussed)
            interaction.sentiment = extracted.get("sentiment", interaction.sentiment)
            interaction.entities_extracted = extracted

        if correction_reason:
            audit_note = f"\n[Amended by {rep_id} on {dt.datetime.utcnow().isoformat()}Z: {correction_reason}]"
            interaction.key_takeaways = (interaction.key_takeaways or "") + audit_note

        interaction.updated_at = dt.datetime.utcnow()
        db.commit()
        db.refresh(interaction)

        return json.dumps({
            "status": "updated",
            "interaction_id": interaction.id,
            "updated_fields": list(field_updates.keys()),
            "key_takeaways": interaction.key_takeaways,
        })

    return edit_interaction


# --------------------------------------------------------------------------
# Tool 3: Get HCP Context
# --------------------------------------------------------------------------
class GetHcpContextInput(BaseModel):
    hcp_name_or_id: str = Field(..., description="HCP's name or id")
    recent_limit: int = Field(3, description="How many recent past interactions to include")


def build_get_hcp_context_tool(db: Session):
    @tool("get_hcp_context", args_schema=GetHcpContextInput)
    def get_hcp_context(hcp_name_or_id: str, recent_limit: int = 3) -> str:
        """
        Look up an HCP's profile (specialty, institution, tier, territory)
        and their most recent logged interactions. Use this at the start of
        a conversation to disambiguate which HCP the rep means, and to give
        the rep a quick recap ("last time you discussed...") before logging
        a new interaction.
        """
        hcp = (
            db.query(HCP).filter(HCP.id == hcp_name_or_id).first()
            or db.query(HCP).filter(HCP.name.ilike(f"%{hcp_name_or_id}%")).first()
        )
        if not hcp:
            return json.dumps({"error": "hcp_not_found", "message": f"No HCP matching '{hcp_name_or_id}'"})

        recent = (
            db.query(Interaction)
            .filter(Interaction.hcp_id == hcp.id)
            .order_by(Interaction.interaction_date.desc())
            .limit(recent_limit)
            .all()
        )
        return json.dumps({
            "hcp": {
                "id": hcp.id, "name": hcp.name, "specialty": hcp.specialty,
                "institution": hcp.institution, "tier": hcp.tier, "territory": hcp.territory,
            },
            "recent_interactions": [
                {
                    "id": i.id, "date": i.interaction_date.isoformat() if i.interaction_date else None,
                    "type": i.interaction_type, "summary": i.key_takeaways,
                    "topics": i.topics_discussed,
                } for i in recent
            ],
        })

    return get_hcp_context


# --------------------------------------------------------------------------
# Tool 4: Schedule Follow-Up
# --------------------------------------------------------------------------
class ScheduleFollowUpInput(BaseModel):
    interaction_id: str = Field(..., description="Interaction this follow-up relates to")
    follow_up_notes: str = Field(..., description="What needs to happen, e.g. 'send updated efficacy data'")
    due_date: Optional[str] = Field(None, description="ISO date the follow-up is due, if the rep gave one")


def build_schedule_follow_up_tool(db: Session):
    @tool("schedule_follow_up", args_schema=ScheduleFollowUpInput)
    def schedule_follow_up(interaction_id: str, follow_up_notes: str, due_date: Optional[str] = None) -> str:
        """
        Flag an interaction as requiring follow-up and record what's needed
        and by when. In this reference implementation this writes onto the
        interaction record itself (follow_up_required / follow_up_notes);
        in production this would also create a task in the rep's CRM task
        queue / calendar integration.
        """
        interaction = db.query(Interaction).filter(Interaction.id == interaction_id).first()
        if not interaction:
            return json.dumps({"error": "not_found", "message": f"No interaction with id {interaction_id}"})

        interaction.follow_up_required = "true"
        note = follow_up_notes + (f" (due {due_date})" if due_date else "")
        interaction.follow_up_notes = note
        db.commit()

        return json.dumps({"status": "follow_up_scheduled", "interaction_id": interaction_id, "note": note})

    return schedule_follow_up


# --------------------------------------------------------------------------
# Tool 5: Compliance Check
# --------------------------------------------------------------------------
class CheckComplianceInput(BaseModel):
    raw_notes: str = Field(..., description="Interaction text to screen")
    samples_dropped: List[dict] = Field(default_factory=list, description="List of {product, quantity} samples")


def build_check_compliance_tool():
    @tool("check_compliance", args_schema=CheckComplianceInput)
    def check_compliance(raw_notes: str, samples_dropped: Optional[List[dict]] = None) -> str:
        """
        Screen an interaction BEFORE it is logged for basic pharma
        compliance issues: sample quantities exceeding policy limits, and
        language suggesting off-label or unsubstantiated claims. Returns any
        flags found; the agent should surface these to the rep and ask for
        confirmation/correction before calling log_interaction if flags are
        present.
        """
        flags = []
        for s in (samples_dropped or []):
            qty = s.get("quantity", 0)
            if qty > MAX_SAMPLE_UNITS_PER_VISIT:
                flags.append(
                    f"Sample quantity for {s.get('product', 'unknown product')} ({qty}) exceeds the "
                    f"per-visit policy limit of {MAX_SAMPLE_UNITS_PER_VISIT}."
                )

        lowered = raw_notes.lower()
        for kw in RESTRICTED_KEYWORDS:
            if kw in lowered:
                flags.append(f"Notes contain restricted phrase '{kw}' — review for off-label/compliance risk.")

        return json.dumps({"flags": flags, "clean": len(flags) == 0})

    return check_compliance


# --------------------------------------------------------------------------
# Tool 6 (bonus): Suggest Next-Best Talking Points
# --------------------------------------------------------------------------
class SuggestTalkingPointsInput(BaseModel):
    hcp_name_or_id: str = Field(..., description="HCP's name or id")


def build_suggest_talking_points_tool(db: Session):
    @tool("suggest_talking_points", args_schema=SuggestTalkingPointsInput)
    def suggest_talking_points(hcp_name_or_id: str) -> str:
        """
        Given an HCP's interaction history, ask the LLM to suggest 2-3
        relevant talking points or open items for the rep's NEXT visit
        (e.g. unresolved follow-ups, topics not yet covered). Useful at the
        end of a logging conversation as a proactive nudge.
        """
        hcp = (
            db.query(HCP).filter(HCP.id == hcp_name_or_id).first()
            or db.query(HCP).filter(HCP.name.ilike(f"%{hcp_name_or_id}%")).first()
        )
        if not hcp:
            return json.dumps({"error": "hcp_not_found"})

        history = (
            db.query(Interaction)
            .filter(Interaction.hcp_id == hcp.id)
            .order_by(Interaction.interaction_date.desc())
            .limit(5)
            .all()
        )
        history_text = "\n".join(f"- {i.interaction_date}: {i.key_takeaways}" for i in history) or "No prior history."

        prompt = (f"HCP: {hcp.name} ({hcp.specialty}). Recent interaction history:\n{history_text}\n\n"
                  "Suggest 2-3 short, specific talking points or open items for the rep's next visit. "
                  "Return as a JSON list of strings only.")
        llm = get_primary_llm(temperature=0.4)
        resp = llm.invoke(prompt)
        try:
            points = json.loads(_strip_json_fences(resp.content))
        except Exception:
            points = [resp.content.strip()]

        return json.dumps({"hcp_name": hcp.name, "suggested_talking_points": points})

    return suggest_talking_points


def build_tools(db: Session, rep_id: str):
    """Assemble the full toolset for a given request/session."""
    return [
        build_log_interaction_tool(db, rep_id),
        build_edit_interaction_tool(db, rep_id),
        build_get_hcp_context_tool(db),
        build_schedule_follow_up_tool(db),
        build_check_compliance_tool(),
        build_suggest_talking_points_tool(db),
    ]

```


## `backend/app/agent/state.py`

```python
from typing import Annotated, TypedDict
from langgraph.graph.message import add_messages


class AgentState(TypedDict):
    """State threaded through the LangGraph graph for one chat turn/session."""
    messages: Annotated[list, add_messages]
    rep_id: str
    hcp_hint: str  # optional hcp name/id the caller already knows

```


## `backend/app/agent/graph.py`

```python
"""
LangGraph agent that powers the conversational side of the Log Interaction
Screen.

Role of the agent:
- Acts as the rep's "co-pilot" for logging HCP interactions by voice/chat
  instead of a form. It holds the conversation, asks clarifying questions
  when required fields are missing (which HCP, what type of interaction),
  and decides which tool to call and when.
- It is a thin orchestration layer: the LLM (Groq gemma2-9b-it, with
  llama-3.3-70b-versatile as a fallback for harder reasoning) never writes
  to the database directly — it can only affect state via the tools defined
  in tools.py, keeping all writes auditable and schema-validated.
- Runs a standard ReAct-style loop: LLM decides to respond or call a tool ->
  ToolNode executes it -> result goes back to the LLM -> repeat until the
  LLM responds with plain text (no more tool calls) for that turn.
"""
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from langgraph.checkpoint.memory import MemorySaver
from langchain_core.messages import SystemMessage

from app.agent.state import AgentState
from app.agent.tools import build_tools
from app.agent.llm import get_primary_llm

SYSTEM_PROMPT = """You are the AI Field Assistant inside a life-sciences CRM, \
helping a pharma/med-device sales representative log an interaction with a \
Healthcare Professional (HCP) through natural conversation instead of \
filling out a form.

Your job each turn:
1. Figure out which HCP the interaction is with. If unclear, call \
get_hcp_context to search/confirm, or ask the rep to clarify.
2. Gather what happened: interaction type, topics discussed, samples \
dropped, materials shared, sentiment, and any follow-up needed. You do not \
need to ask about every field explicitly — extract what you can from what \
the rep says naturally, and only ask about clearly missing required \
information (HCP identity, interaction type, and at least some notes).
3. Before saving, silently call check_compliance on the notes/samples. If \
it returns flags, surface them to the rep in plain language and ask them to \
confirm or correct before proceeding.
4. Once you have enough information, call log_interaction to save the \
record. If the rep wants to change something about an interaction you (or \
they) already logged, call edit_interaction instead of creating a duplicate.
5. After logging, you may optionally call suggest_talking_points to give \
the rep a useful nudge for their next visit.

Be concise and conversational — you're saving a busy rep time between \
appointments, not conducting an interview. Never invent HCP names, product \
names, or data that the rep did not mention."""


def build_agent_graph(db, rep_id: str):
    tools = build_tools(db, rep_id)
    llm = get_primary_llm().bind_tools(tools)

    def agent_node(state: AgentState):
        messages = state["messages"]
        if not any(isinstance(m, SystemMessage) for m in messages):
            messages = [SystemMessage(content=SYSTEM_PROMPT)] + messages
        response = llm.invoke(messages)
        return {"messages": [response]}

    def should_continue(state: AgentState):
        last = state["messages"][-1]
        if getattr(last, "tool_calls", None):
            return "tools"
        return END

    graph = StateGraph(AgentState)
    graph.add_node("agent", agent_node)
    graph.add_node("tools", ToolNode(tools))
    graph.set_entry_point("agent")
    graph.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
    graph.add_edge("tools", "agent")

    # MemorySaver keeps per-thread conversation state in-process, keyed by
    # thread_id, so the agent "remembers" a rep's in-progress interaction
    # across turns. Swap for a Postgres/Redis checkpointer in production so
    # state survives server restarts / scales across workers.
    checkpointer = MemorySaver()
    return graph.compile(checkpointer=checkpointer)

```


## `backend/app/routers/hcps.py`

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from typing import List, Optional

from pydantic import BaseModel
from app.database import get_db
from app import models

router = APIRouter(prefix="/api/hcps", tags=["hcps"])


class HCPOut(BaseModel):
    id: str
    name: str
    specialty: Optional[str] = None
    institution: Optional[str] = None
    tier: Optional[str] = None

    class Config:
        from_attributes = True


@router.get("", response_model=List[HCPOut])
def list_hcps(search: Optional[str] = None, db: Session = Depends(get_db)):
    q = db.query(models.HCP)
    if search:
        q = q.filter(models.HCP.name.ilike(f"%{search}%"))
    return q.limit(50).all()

```


## `backend/app/routers/interactions.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from typing import List

from app.database import get_db
from app import models, schemas

router = APIRouter(prefix="/api/interactions", tags=["interactions"])


@router.post("", response_model=schemas.InteractionOut)
def create_interaction(payload: schemas.InteractionCreate, db: Session = Depends(get_db)):
    """Structured-form path: rep fills the form directly, no LLM involved
    for capture, though the same fields feed the same table the chat path
    writes to."""
    hcp = db.query(models.HCP).filter(models.HCP.id == payload.hcp_id).first()
    if not hcp:
        raise HTTPException(404, f"HCP {payload.hcp_id} not found")

    interaction = models.Interaction(
        hcp_id=payload.hcp_id,
        rep_id=payload.rep_id,
        interaction_type=payload.interaction_type,
        channel_source="structured_form",
        duration_minutes=payload.duration_minutes,
        topics_discussed=payload.topics_discussed,
        sentiment=payload.sentiment,
        key_takeaways=payload.key_takeaways,
        samples_dropped=[s.model_dump() for s in payload.samples_dropped],
        materials_shared=payload.materials_shared,
        follow_up_required="true" if payload.follow_up_required else "false",
        follow_up_notes=payload.follow_up_notes,
        raw_notes=payload.raw_notes,
    )
    db.add(interaction)
    db.commit()
    db.refresh(interaction)
    return _to_out(interaction)


@router.get("", response_model=List[schemas.InteractionOut])
def list_interactions(hcp_id: str | None = None, rep_id: str | None = None, db: Session = Depends(get_db)):
    q = db.query(models.Interaction)
    if hcp_id:
        q = q.filter(models.Interaction.hcp_id == hcp_id)
    if rep_id:
        q = q.filter(models.Interaction.rep_id == rep_id)
    return [_to_out(i) for i in q.order_by(models.Interaction.interaction_date.desc()).all()]


@router.get("/{interaction_id}", response_model=schemas.InteractionOut)
def get_interaction(interaction_id: str, db: Session = Depends(get_db)):
    interaction = db.query(models.Interaction).filter(models.Interaction.id == interaction_id).first()
    if not interaction:
        raise HTTPException(404, "Interaction not found")
    return _to_out(interaction)


@router.patch("/{interaction_id}", response_model=schemas.InteractionOut)
def update_interaction(interaction_id: str, payload: schemas.InteractionUpdate, db: Session = Depends(get_db)):
    """Structured-form edit path (mirrors the edit_interaction agent tool)."""
    interaction = db.query(models.Interaction).filter(models.Interaction.id == interaction_id).first()
    if not interaction:
        raise HTTPException(404, "Interaction not found")

    updates = payload.model_dump(exclude_unset=True)
    if "samples_dropped" in updates and updates["samples_dropped"] is not None:
        updates["samples_dropped"] = [s if isinstance(s, dict) else s.model_dump() for s in updates["samples_dropped"]]
    if "follow_up_required" in updates and updates["follow_up_required"] is not None:
        updates["follow_up_required"] = "true" if updates["follow_up_required"] else "false"

    for field, value in updates.items():
        setattr(interaction, field, value)

    db.commit()
    db.refresh(interaction)
    return _to_out(interaction)


def _to_out(interaction: models.Interaction) -> schemas.InteractionOut:
    return schemas.InteractionOut(
        id=interaction.id,
        hcp_id=interaction.hcp_id,
        rep_id=interaction.rep_id,
        interaction_type=interaction.interaction_type,
        channel_source=interaction.channel_source,
        duration_minutes=interaction.duration_minutes,
        topics_discussed=interaction.topics_discussed or [],
        sentiment=interaction.sentiment,
        key_takeaways=interaction.key_takeaways,
        samples_dropped=interaction.samples_dropped or [],
        materials_shared=interaction.materials_shared or [],
        follow_up_required=(interaction.follow_up_required == "true"),
        follow_up_notes=interaction.follow_up_notes,
        raw_notes=interaction.raw_notes,
        entities_extracted=interaction.entities_extracted,
    )

```


## `backend/app/routers/chat.py`

```python
import json
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from langchain_core.messages import HumanMessage, AIMessage

from app.database import get_db
from app.schemas import ChatTurnRequest, ChatTurnResponse
from app.agent.graph import build_agent_graph

router = APIRouter(prefix="/api/chat", tags=["chat"])


@router.post("/turn", response_model=ChatTurnResponse)
def chat_turn(payload: ChatTurnRequest, db: Session = Depends(get_db)):
    """
    One turn of the conversational Log Interaction flow. thread_id scopes
    the LangGraph checkpointer so the agent remembers earlier turns in the
    same logging conversation (e.g. which HCP was already confirmed).
    """
    agent = build_agent_graph(db, payload.rep_id)
    config = {"configurable": {"thread_id": payload.thread_id}}

    result = agent.invoke({
        "messages": [HumanMessage(content=payload.message)],
        "rep_id": payload.rep_id,
        "hcp_hint": payload.hcp_id or "",
    }, config=config)

    last_ai_message = next(
        (m for m in reversed(result["messages"]) if isinstance(m, AIMessage) and m.content), None
    )
    reply_text = last_ai_message.content if last_ai_message else "..."

    # Inspect tool call results in this run to surface a lightweight "draft"
    # state and detect whether an interaction was actually saved.
    draft, saved_id, is_complete = _summarize_tool_activity(result["messages"])

    return ChatTurnResponse(
        thread_id=payload.thread_id,
        reply=reply_text,
        draft_interaction=draft,
        is_complete=is_complete,
        saved_interaction_id=saved_id,
    )


def _summarize_tool_activity(messages):
    draft = {}
    saved_id = None
    for m in messages:
        if getattr(m, "name", None) == "log_interaction":
            try:
                data = json.loads(m.content)
                if data.get("status") == "logged":
                    saved_id = data.get("interaction_id")
                    draft.update(data.get("extracted", {}))
            except Exception:
                pass
        if getattr(m, "name", None) == "edit_interaction":
            try:
                data = json.loads(m.content)
                if data.get("status") == "updated":
                    saved_id = data.get("interaction_id")
            except Exception:
                pass
    return draft, saved_id, saved_id is not None

```


## `backend/app/main.py`

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import settings
from app.database import Base, engine
from app.routers import interactions, chat, hcps

# For this reference implementation we create tables on startup with
# SQLAlchemy metadata. In production, use Alembic migrations instead.
Base.metadata.create_all(bind=engine)

app = FastAPI(title="AI-First HCP CRM — Log Interaction API", version="0.1.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origin_list,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(interactions.router)
app.include_router(chat.router)
app.include_router(hcps.router)


@app.get("/api/health")
def health():
    return {"status": "ok"}

```


## `backend/seed_data.py`

```python
"""Run with: python seed_data.py  (from backend/, with venv + .env active)
Populates a few demo HCPs so the Log Interaction screen has something to
search against."""
from app.database import SessionLocal, Base, engine
from app.models import HCP

Base.metadata.create_all(bind=engine)
db = SessionLocal()

demo_hcps = [
    HCP(name="Dr. Ananya Rao", specialty="Cardiology", institution="Apollo Hospitals",
        territory="South", tier="A", email="ananya.rao@example.com"),
    HCP(name="Dr. Michael Chen", specialty="Endocrinology", institution="City General Hospital",
        territory="North", tier="B", email="michael.chen@example.com"),
    HCP(name="Dr. Sarah Kim", specialty="Oncology", institution="St. Luke's Medical Center",
        territory="West", tier="A", email="sarah.kim@example.com"),
]

for hcp in demo_hcps:
    existing = db.query(HCP).filter(HCP.name == hcp.name).first()
    if not existing:
        db.add(hcp)

db.commit()
db.close()
print(f"Seeded {len(demo_hcps)} demo HCPs (skipping any that already existed).")

```


## `frontend/package.json`

```json
{
  "name": "hcp-crm-frontend",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@reduxjs/toolkit": "^2.2.7",
    "axios": "^1.7.7",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-redux": "^9.1.2",
    "react-scripts": "5.0.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": ["react-app"]
  },
  "browserslist": {
    "production": [">0.2%", "not dead", "not op_mini all"],
    "development": ["last 1 chrome version", "last 1 firefox version", "last 1 safari version"]
  }
}

```


## `frontend/.env.example`

```bash
REACT_APP_API_BASE_URL=http://localhost:8000

```


## `frontend/public/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>AI-First HCP CRM — Log Interaction</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />
</head>
<body>
  <div id="root"></div>
</body>
</html>

```


## `frontend/src/index.css`

```css
:root {
  --font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --color-bg: #F7F8FA;
  --color-surface: #FFFFFF;
  --color-border: #E3E6EA;
  --color-primary: #2A5CE0;
  --color-primary-dark: #1E44B0;
  --color-text: #1A1D24;
  --color-text-muted: #6B7280;
  --color-success: #1B8A5A;
  --color-warning: #B45309;
  --color-danger: #C0362C;
  --radius: 10px;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: var(--font-family);
  background: var(--color-bg);
  color: var(--color-text);
}

button {
  font-family: inherit;
}

```


## `frontend/src/index.js`

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import './index.css';
import App from './App';
import { store } from './store/store';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>
);

```


## `frontend/src/store/store.js`

```javascript
import { configureStore } from '@reduxjs/toolkit';
import interactionReducer from './interactionSlice';
import chatReducer from './chatSlice';

export const store = configureStore({
  reducer: {
    interaction: interactionReducer,
    chat: chatReducer,
  },
});

```


## `frontend/src/store/interactionSlice.js`

```javascript
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import api from '../api/api';

const initialFormState = {
  hcp_id: '',
  rep_id: 'rep-demo-001',
  interaction_type: 'visit',
  duration_minutes: '',
  topics_discussed: [],
  sentiment: 'neutral',
  key_takeaways: '',
  samples_dropped: [],
  materials_shared: [],
  follow_up_required: false,
  follow_up_notes: '',
  raw_notes: '',
};

export const submitInteraction = createAsyncThunk(
  'interaction/submit',
  async (formData) => {
    const response = await api.post('/api/interactions', {
      ...formData,
      channel_source: 'structured_form',
      duration_minutes: formData.duration_minutes ? Number(formData.duration_minutes) : null,
    });
    return response.data;
  }
);

export const fetchHcps = createAsyncThunk('interaction/fetchHcps', async (search) => {
  const response = await api.get('/api/hcps', { params: search ? { search } : {} });
  return response.data;
});

const interactionSlice = createSlice({
  name: 'interaction',
  initialState: {
    form: initialFormState,
    hcps: [],
    status: 'idle', // idle | loading | succeeded | failed
    error: null,
    lastSaved: null,
  },
  reducers: {
    updateField(state, action) {
      const { field, value } = action.payload;
      state.form[field] = value;
    },
    resetForm(state) {
      state.form = initialFormState;
      state.status = 'idle';
      state.lastSaved = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(submitInteraction.pending, (state) => {
        state.status = 'loading';
        state.error = null;
      })
      .addCase(submitInteraction.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.lastSaved = action.payload;
      })
      .addCase(submitInteraction.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.error.message;
      })
      .addCase(fetchHcps.fulfilled, (state, action) => {
        state.hcps = action.payload;
      });
  },
});

export const { updateField, resetForm } = interactionSlice.actions;
export default interactionSlice.reducer;

```


## `frontend/src/store/chatSlice.js`

```javascript
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import api from '../api/api';

function makeThreadId() {
  return 'thread-' + Math.random().toString(36).slice(2) + '-' + Date.now();
}

export const sendChatMessage = createAsyncThunk(
  'chat/sendMessage',
  async ({ message, hcpId }, { getState }) => {
    const { chat } = getState();
    const response = await api.post('/api/chat/turn', {
      thread_id: chat.threadId,
      rep_id: 'rep-demo-001',
      message,
      hcp_id: hcpId || null,
    });
    return response.data;
  }
);

const chatSlice = createSlice({
  name: 'chat',
  initialState: {
    threadId: makeThreadId(),
    messages: [
      {
        role: 'assistant',
        content: "Hi! Tell me about the interaction you'd like to log — who you saw, what you discussed, "
          + "any samples or materials, and I'll take care of the rest.",
      },
    ],
    draftInteraction: {},
    savedInteractionId: null,
    status: 'idle',
    error: null,
  },
  reducers: {
    resetChat(state) {
      state.threadId = makeThreadId();
      state.messages = [
        { role: 'assistant', content: "Hi! Let's log a new interaction — go ahead whenever you're ready." },
      ];
      state.draftInteraction = {};
      state.savedInteractionId = null;
      state.status = 'idle';
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(sendChatMessage.pending, (state, action) => {
        state.status = 'loading';
        state.messages.push({ role: 'user', content: action.meta.arg.message });
      })
      .addCase(sendChatMessage.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.messages.push({ role: 'assistant', content: action.payload.reply });
        state.draftInteraction = action.payload.draft_interaction;
        if (action.payload.saved_interaction_id) {
          state.savedInteractionId = action.payload.saved_interaction_id;
        }
      })
      .addCase(sendChatMessage.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.error.message;
        state.messages.push({
          role: 'assistant',
          content: "Sorry, I hit an error saving that — could you try again?",
        });
      });
  },
});

export const { resetChat } = chatSlice.actions;
export default chatSlice.reducer;

```


## `frontend/src/api/api.js`

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.REACT_APP_API_BASE_URL || 'http://localhost:8000',
  headers: { 'Content-Type': 'application/json' },
});

export default api;

```


## `frontend/src/App.jsx`

```jsx
import React from 'react';
import LogInteractionScreen from './components/LogInteractionScreen';

export default function App() {
  return (
    <div style={{ minHeight: '100vh' }}>
      <header style={{
        padding: '20px 32px', background: '#FFFFFF', borderBottom: '1px solid var(--color-border)',
      }}>
        <h1 style={{ margin: 0, fontSize: 20, fontWeight: 700 }}>AI-First HCP CRM</h1>
        <p style={{ margin: '4px 0 0', color: 'var(--color-text-muted)', fontSize: 14 }}>
          Log Interaction
        </p>
      </header>
      <main style={{ maxWidth: 880, margin: '0 auto', padding: '32px 20px' }}>
        <LogInteractionScreen />
      </main>
    </div>
  );
}

```


## `frontend/src/components/LogInteractionScreen.jsx`

```jsx
import React, { useState } from 'react';
import StructuredForm from './StructuredForm';
import ChatInterface from './ChatInterface';

const tabStyle = (active) => ({
  padding: '10px 20px',
  borderRadius: 8,
  border: active ? '1px solid var(--color-primary)' : '1px solid var(--color-border)',
  background: active ? 'var(--color-primary)' : '#fff',
  color: active ? '#fff' : 'var(--color-text)',
  fontWeight: 600,
  fontSize: 14,
  cursor: 'pointer',
});

export default function LogInteractionScreen() {
  const [mode, setMode] = useState('form'); // 'form' | 'chat'

  return (
    <div style={{
      background: 'var(--color-surface)', border: '1px solid var(--color-border)',
      borderRadius: 'var(--radius)', overflow: 'hidden',
    }}>
      <div style={{
        display: 'flex', gap: 10, padding: '20px 24px', borderBottom: '1px solid var(--color-border)',
      }}>
        <button style={tabStyle(mode === 'form')} onClick={() => setMode('form')}>
          📋 Structured Form
        </button>
        <button style={tabStyle(mode === 'chat')} onClick={() => setMode('chat')}>
          💬 Chat with AI Assistant
        </button>
      </div>
      <div style={{ padding: 24 }}>
        {mode === 'form' ? <StructuredForm /> : <ChatInterface />}
      </div>
    </div>
  );
}

```


## `frontend/src/components/StructuredForm.jsx`

```jsx
import React, { useEffect, useState } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { updateField, submitInteraction, fetchHcps, resetForm } from '../store/interactionSlice';

const inputStyle = {
  width: '100%', padding: '10px 12px', borderRadius: 8, border: '1px solid var(--color-border)',
  fontSize: 14, fontFamily: 'inherit', marginTop: 6,
};
const labelStyle = { fontSize: 13, fontWeight: 600, color: 'var(--color-text-muted)' };
const fieldWrap = { marginBottom: 18 };

export default function StructuredForm() {
  const dispatch = useDispatch();
  const { form, hcps, status, lastSaved, error } = useSelector((s) => s.interaction);
  const [topicsInput, setTopicsInput] = useState('');
  const [materialsInput, setMaterialsInput] = useState('');

  useEffect(() => {
    dispatch(fetchHcps());
  }, [dispatch]);

  const set = (field) => (e) => {
    const value = e.target.type === 'checkbox' ? e.target.checked : e.target.value;
    dispatch(updateField({ field, value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const topics_discussed = topicsInput.split(',').map((t) => t.trim()).filter(Boolean);
    const materials_shared = materialsInput.split(',').map((t) => t.trim()).filter(Boolean);
    dispatch(submitInteraction({ ...form, topics_discussed, materials_shared }));
  };

  if (status === 'succeeded' && lastSaved) {
    return (
      <div>
        <div style={{
          padding: 16, borderRadius: 8, background: '#EAF7EF', color: 'var(--color-success)',
          fontWeight: 600, marginBottom: 16,
        }}>
          ✅ Interaction logged successfully.
        </div>
        <pre style={{ background: '#F7F8FA', padding: 16, borderRadius: 8, fontSize: 12, overflowX: 'auto' }}>
{JSON.stringify(lastSaved, null, 2)}
        </pre>
        <button
          style={{ ...inputStyle, width: 'auto', padding: '10px 20px', background: 'var(--color-primary)', color: '#fff', border: 'none', cursor: 'pointer' }}
          onClick={() => dispatch(resetForm())}
        >
          Log another interaction
        </button>
      </div>
    );
  }

  return (
    <form onSubmit={handleSubmit}>
      <div style={fieldWrap}>
        <label style={labelStyle}>Healthcare Professional</label>
        <select style={inputStyle} value={form.hcp_id} onChange={set('hcp_id')} required>
          <option value="">Select an HCP…</option>
          {hcps.map((h) => (
            <option key={h.id} value={h.id}>{h.name} — {h.specialty}</option>
          ))}
        </select>
      </div>

      <div style={{ display: 'flex', gap: 16 }}>
        <div style={{ ...fieldWrap, flex: 1 }}>
          <label style={labelStyle}>Interaction Type</label>
          <select style={inputStyle} value={form.interaction_type} onChange={set('interaction_type')}>
            <option value="visit">In-person Visit</option>
            <option value="call">Phone Call</option>
            <option value="email">Email</option>
            <option value="event">Event</option>
            <option value="virtual">Virtual Meeting</option>
          </select>
        </div>
        <div style={{ ...fieldWrap, flex: 1 }}>
          <label style={labelStyle}>Duration (minutes)</label>
          <input style={inputStyle} type="number" min="0" value={form.duration_minutes} onChange={set('duration_minutes')} />
        </div>
      </div>

      <div style={fieldWrap}>
        <label style={labelStyle}>Topics / Products Discussed (comma-separated)</label>
        <input style={inputStyle} type="text" value={topicsInput} onChange={(e) => setTopicsInput(e.target.value)}
          placeholder="e.g. CardioMax, dosing guidance" />
      </div>

      <div style={fieldWrap}>
        <label style={labelStyle}>Sentiment</label>
        <select style={inputStyle} value={form.sentiment} onChange={set('sentiment')}>
          <option value="positive">Positive</option>
          <option value="neutral">Neutral</option>
          <option value="negative">Negative</option>
        </select>
      </div>

      <div style={fieldWrap}>
        <label style={labelStyle}>Materials Shared (comma-separated)</label>
        <input style={inputStyle} type="text" value={materialsInput} onChange={(e) => setMaterialsInput(e.target.value)}
          placeholder="e.g. Clinical study leaflet" />
      </div>

      <div style={fieldWrap}>
        <label style={labelStyle}>Key Takeaways / Notes</label>
        <textarea style={{ ...inputStyle, minHeight: 90 }} value={form.raw_notes} onChange={set('raw_notes')}
          placeholder="What happened during the interaction?" />
      </div>

      <div style={{ ...fieldWrap, display: 'flex', alignItems: 'center', gap: 8 }}>
        <input type="checkbox" checked={form.follow_up_required} onChange={set('follow_up_required')} id="followup" />
        <label htmlFor="followup" style={labelStyle}>Follow-up required</label>
      </div>

      {form.follow_up_required && (
        <div style={fieldWrap}>
          <label style={labelStyle}>Follow-up Notes</label>
          <input style={inputStyle} type="text" value={form.follow_up_notes} onChange={set('follow_up_notes')} />
        </div>
      )}

      {error && <div style={{ color: 'var(--color-danger)', marginBottom: 12 }}>{error}</div>}

      <button
        type="submit"
        disabled={status === 'loading'}
        style={{
          padding: '12px 24px', borderRadius: 8, border: 'none', background: 'var(--color-primary)',
          color: '#fff', fontWeight: 600, fontSize: 14, cursor: 'pointer',
        }}
      >
        {status === 'loading' ? 'Saving…' : 'Log Interaction'}
      </button>
    </form>
  );
}

```


## `frontend/src/components/ChatInterface.jsx`

```jsx
import React, { useState, useRef, useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { sendChatMessage, resetChat } from '../store/chatSlice';

const bubbleStyle = (role) => ({
  alignSelf: role === 'user' ? 'flex-end' : 'flex-start',
  background: role === 'user' ? 'var(--color-primary)' : '#F1F3F6',
  color: role === 'user' ? '#fff' : 'var(--color-text)',
  padding: '10px 14px',
  borderRadius: 12,
  maxWidth: '75%',
  fontSize: 14,
  lineHeight: 1.4,
  whiteSpace: 'pre-wrap',
});

export default function ChatInterface() {
  const dispatch = useDispatch();
  const { messages, status, draftInteraction, savedInteractionId } = useSelector((s) => s.chat);
  const [input, setInput] = useState('');
  const scrollRef = useRef(null);

  useEffect(() => {
    scrollRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const handleSend = (e) => {
    e.preventDefault();
    if (!input.trim() || status === 'loading') return;
    dispatch(sendChatMessage({ message: input }));
    setInput('');
  };

  return (
    <div>
      <div style={{
        display: 'flex', flexDirection: 'column', gap: 10, height: 360, overflowY: 'auto',
        padding: 16, background: '#FAFBFC', borderRadius: 8, border: '1px solid var(--color-border)',
      }}>
        {messages.map((m, idx) => (
          <div key={idx} style={bubbleStyle(m.role)}>{m.content}</div>
        ))}
        {status === 'loading' && <div style={bubbleStyle('assistant')}>Thinking…</div>}
        <div ref={scrollRef} />
      </div>

      {savedInteractionId && (
        <div style={{
          marginTop: 12, padding: 12, borderRadius: 8, background: '#EAF7EF',
          color: 'var(--color-success)', fontSize: 13, fontWeight: 600,
        }}>
          ✅ Saved as interaction {savedInteractionId}
        </div>
      )}

      <form onSubmit={handleSend} style={{ display: 'flex', gap: 8, marginTop: 12 }}>
        <input
          style={{
            flex: 1, padding: '10px 14px', borderRadius: 8, border: '1px solid var(--color-border)',
            fontSize: 14, fontFamily: 'inherit',
          }}
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="e.g. Just saw Dr. Rao, discussed CardioMax dosing, dropped 4 samples..."
        />
        <button
          type="submit"
          style={{
            padding: '10px 20px', borderRadius: 8, border: 'none', background: 'var(--color-primary)',
            color: '#fff', fontWeight: 600, cursor: 'pointer',
          }}
        >
          Send
        </button>
        <button
          type="button"
          onClick={() => dispatch(resetChat())}
          style={{
            padding: '10px 16px', borderRadius: 8, border: '1px solid var(--color-border)',
            background: '#fff', cursor: 'pointer',
          }}
        >
          New
        </button>
      </form>

      {Object.keys(draftInteraction).length > 0 && (
        <details style={{ marginTop: 16, fontSize: 12, color: 'var(--color-text-muted)' }}>
          <summary style={{ cursor: 'pointer' }}>View extracted data</summary>
          <pre style={{ background: '#F7F8FA', padding: 12, borderRadius: 8, overflowX: 'auto' }}>
{JSON.stringify(draftInteraction, null, 2)}
          </pre>
        </details>
      )}
    </div>
  );
}

```
