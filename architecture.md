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
