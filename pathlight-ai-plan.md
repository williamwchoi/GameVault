# Pathlight AI App - n8n Client Automation Platform

## Context

Pathlight AI automates the entire lifecycle of an n8n development consultancy — from ingesting client meeting recordings through delivering production n8n workflows. The system is an AI-powered agency where specialized agents handle intake, proposals, project management, engineering, and client communication, coordinated by an orchestrator.

**Repo**: `williamwchoi/pathlight-ai-app`
**Agent framework**: Claude Agent SDK (Anthropic's official SDK)
**Intake method**: File upload first, meeting platform integrations (Zoom/Meet/Teams) later
**Environment**: Docker Compose — local dev + production on Hetzner VPS

---

## The App: Two Interfaces

This is a **Next.js web app** with two route groups in one codebase:

### Admin Dashboard (for you, the operator)
- Upload meeting recordings and see extracted requirements
- Review/edit auto-generated proposals before sending
- Kanban task board for all projects
- Monitor AI agent activity (PM decisions, Build Agent outputs)
- Override any AI decision
- Manage pricing rules and settings
- Analytics: revenue, agent performance, token costs

### Client Portal (for your clients)
- Magic link login (no password)
- View project status and task progress
- Review and approve proposals
- Submit new requests or change requests
- Preview deployed n8n workflows

Both share the same backend and database — different auth scopes and views of the same data.

---

## Multi-Agent Architecture (Claude Agent SDK)

8 agents. Orchestrator dispatches. Each specialist gets only the context it needs. Redis + Celery for async communication. PostgreSQL is the source of truth.

```
┌─────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR AGENT                     │
│  Routes events → specialist agents                       │
│  Maintains project state machine                         │
│  Decides when human review is needed                     │
└────────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┘
         │      │      │      │      │      │      │
    ┌────▼─┐ ┌──▼──┐ ┌▼────┐ ┌▼────┐ ┌▼────┐ ┌▼───┐ ┌▼────┐
    │INTAKE│ │PROP │ │PLAN │ │ PM  │ │BUILD│ │ QA │ │COMMS│
    │AGENT │ │AGENT│ │AGENT│ │AGENT│ │AGENT│ │AGENT│ │AGENT│
    └──────┘ └─────┘ └─────┘ └─────┘ └─────┘ └────┘ └─────┘
```

| Agent | Role | Context In | Context Out | Tools |
|-------|------|-----------|-------------|-------|
| **Orchestrator** | Dispatch + state machine | Event type + metadata | Agent invocations, state transitions | DB, event bus, agent invoke |
| **Intake** | Transcribe + extract requirements | S3 URL, client_id | requirements[], pain_points[], integrations[] | Whisper API, Claude, S3, DB |
| **Proposal Writer** | Generate scoped proposals | Requirements JSON, pricing rules | Proposal markdown, pricing breakdown | Claude, pricing engine, DB |
| **Planner** | Break scope into tasks | Approved scope_items, integrations | Task tree with deps, priorities, hours | Claude, DB |
| **PM** | Ongoing project management | Task board state, timeline | Priority reorders, status updates, escalations | Claude, DB, notifications |
| **Build** | Generate n8n workflows | Task desc, integrations, templates | Validated n8n workflow JSON | Claude, n8n API, validator |
| **QA** | Validate before delivery | Artifact to review | Pass/fail + issues + fixes | Claude, n8n API, validators |
| **Comms** | Client communication | Comm trigger, project summary | Email/notification content | Email service, DB |

### Agent Communication Flow

```
meeting_uploaded → Orchestrator → Intake Agent → requirements_extracted
  → Orchestrator → Proposal Agent → proposal_generated
  → Orchestrator → QA Agent → proposal_reviewed
  → Orchestrator → Comms Agent → client_notified
  → Client approves → Orchestrator → Planner Agent → tasks_created
  → Orchestrator → PM Agent (scheduled) → manages backlog
  → PM Agent → Build Agent (per task) → workflow_built
  → Orchestrator → QA Agent → workflow_validated → deployed to n8n
```

---

## n8n Build Agent — Deep Dive

This is the most technically complex component. Here's exactly how it works:

### Flow
1. **PM Agent assigns a task** like: "Build a workflow that syncs new HubSpot contacts to Google Sheets and sends a Slack notification"
2. **Build Agent receives**: task description + list of available n8n node types + reference template JSONs for similar patterns + available credentials
3. **Claude generates n8n workflow JSON** — the actual `{nodes: [...], connections: {...}}` structure:
   - Each node: type (`n8n-nodes-base.hubspotTrigger`), parameters, x/y position
   - Connections: source node → destination node mappings
   - Credential references (by ID, not raw secrets)
4. **Validator checks the JSON** — node types exist, connections reference valid nodes, required params present, positions set (n8n UI needs these to render)
5. **Push to n8n via REST API**:
   - `POST /api/v1/workflows` creates the workflow
   - `PATCH /api/v1/workflows/{id}/activate` turns it on
6. **QA Agent smoke-tests** — triggers the workflow, verifies output

### Template Library
We maintain 5-10 common workflow templates in `n8n/workflows/templates/`. Claude doesn't generate from scratch — it references these and adapts. Templates include:
- Slack notification patterns
- Google Sheets sync
- Email automation
- Webhook handlers
- CRM triggers (HubSpot, Salesforce)
- Data transformation pipelines

### Example Generated Workflow JSON
```json
{
  "name": "HubSpot → Sheets + Slack",
  "nodes": [
    {
      "name": "HubSpot Trigger",
      "type": "n8n-nodes-base.hubspotTrigger",
      "position": [250, 300],
      "parameters": { "eventsUi": { "values": [{ "name": "contact.creation" }] } }
    },
    {
      "name": "Google Sheets",
      "type": "n8n-nodes-base.googleSheets",
      "position": [500, 200],
      "parameters": { "operation": "appendOrUpdate", "sheetName": "Contacts" }
    },
    {
      "name": "Slack",
      "type": "n8n-nodes-base.slack",
      "position": [500, 400],
      "parameters": { "channel": "#new-contacts", "text": "New contact: {{$json.firstname}}" }
    }
  ],
  "connections": {
    "HubSpot Trigger": { "main": [[
      { "node": "Google Sheets", "type": "main", "index": 0 },
      { "node": "Slack", "type": "main", "index": 0 }
    ]]}
  }
}
```

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|----------|
| Frontend | Next.js 14 (App Router, TypeScript, shadcn/ui) | SSR, good DX |
| Backend | Python / FastAPI | Best LLM/agent ecosystem, async, Pydantic |
| Agent Framework | Claude Agent SDK | Official multi-agent orchestration |
| Database | PostgreSQL 16 + pgvector | Relational + vector search |
| Queue/Cache | Redis + Celery | Background agent tasks, event bus |
| AI/LLM | Claude API (via Agent SDK) | All agent intelligence |
| Transcription | OpenAI Whisper API / gpt-4o-transcribe | Audio → text |
| n8n | Self-hosted (Docker) | Full API access |
| Auth | NextAuth.js + magic links | Portal access |
| Storage | MinIO (local) | Recordings, documents |

---

## Data Models

```
Client        → id, name, company, email, phone, created_at
Meeting       → id, client_id, project_id?, recording_url, transcript,
                extracted_requirements (jsonb), status
Project       → id, client_id, name, status (lead → proposal_sent → approved → in_progress → delivered)
Proposal      → id, project_id, version, content_markdown, scope_items (jsonb),
                pricing_breakdown (jsonb), total_price_cents, status
PricingRule   → id, rule_type, name, value_cents, multiplier, conditions (jsonb), active
Task          → id, project_id, parent_task_id?, title, description, task_type,
                status, priority, estimated_hours, depends_on (UUID[]), assigned_to
Workflow      → id, project_id, task_id?, name, n8n_workflow_id, workflow_json (jsonb),
                status, complexity_score, integrations[]
ClientRequest → id, client_id, project_id?, request_type, content, status, ai_triage_result (jsonb)
ActivityLog   → id, project_id?, actor, action, details (jsonb)
AgentRun      → id, agent_type, project_id?, input_summary, output_summary,
                tokens_used, duration_ms, status, created_at
```

---

## File Structure

```
pathlight-ai-app/
├── docker-compose.yml              # pg, redis, minio, n8n, backend, frontend, worker, beat
├── .env.example
├── .gitignore
│
├── backend/
│   ├── pyproject.toml
│   ├── Dockerfile
│   ├── alembic.ini + alembic/versions/
│   ├── app/
│   │   ├── main.py                  # FastAPI entry
│   │   ├── config.py, database.py
│   │   ├── models/                  # SQLAlchemy: client, meeting, project, proposal, task, workflow, etc.
│   │   ├── schemas/                 # Pydantic request/response
│   │   ├── routers/                 # API endpoints: clients, meetings, projects, proposals, tasks, workflows, portal, ai_pm
│   │   ├── services/
│   │   │   ├── transcription.py     # Whisper
│   │   │   ├── pricing_engine.py    # Deterministic (NOT AI)
│   │   │   ├── n8n_client.py        # n8n REST API wrapper
│   │   │   └── notification.py
│   │   ├── agents/                  # ** Claude Agent SDK multi-agent system **
│   │   │   ├── base.py              # Base class: context builder, tool registry, output schema, tracking
│   │   │   ├── orchestrator.py      # Dispatcher + state machine
│   │   │   ├── intake_agent.py      # Meeting → requirements
│   │   │   ├── proposal_agent.py    # Requirements → proposal
│   │   │   ├── planner_agent.py     # Scope → tasks
│   │   │   ├── pm_agent.py          # Project management
│   │   │   ├── build_agent.py       # Task → n8n workflow
│   │   │   ├── qa_agent.py          # Validation
│   │   │   ├── comms_agent.py       # Client comms
│   │   │   ├── tools/               # Per-agent tool definitions
│   │   │   │   ├── db_tools.py, n8n_tools.py, s3_tools.py, notification_tools.py
│   │   │   └── prompts/             # System prompts per agent
│   │   ├── workers/
│   │   │   ├── celery_app.py
│   │   │   └── agent_tasks.py
│   │   └── utils/ (s3.py, embeddings.py)
│   └── tests/
│
├── frontend/
│   ├── package.json, Dockerfile, next.config.js, tailwind.config.ts
│   ├── src/
│   │   ├── app/
│   │   │   ├── (admin)/             # YOUR dashboard
│   │   │   │   ├── dashboard/       # Overview
│   │   │   │   ├── clients/         # Client management
│   │   │   │   ├── projects/[id]/   # Tasks, workflows, proposal tabs
│   │   │   │   ├── meetings/        # Upload + review
│   │   │   │   └── ai-pm/           # Agent activity log
│   │   │   ├── (portal)/            # CLIENT dashboard
│   │   │   │   ├── portal/          # Client home
│   │   │   │   ├── projects/[id]/   # Status + progress
│   │   │   │   ├── proposals/       # Review + approve
│   │   │   │   └── requests/        # Submit requests
│   │   │   └── api/[...proxy]/      # BFF proxy to backend
│   │   ├── components/ (ui/, dashboard/, portal/)
│   │   └── lib/ (api.ts, auth.ts)
│
├── n8n/
│   ├── Dockerfile
│   └── workflows/templates/         # Reference workflow JSONs
│
└── infra/docker/                    # Per-service Dockerfiles
```

---

## Implementation Phases

### Phase 1: Foundation + Intake Agent (Weeks 1-3)
- Create repo, Docker Compose (pg, redis, minio, n8n, backend, frontend)
- All SQLAlchemy models + Alembic migrations
- `agents/base.py` — Claude Agent SDK base class
- `agents/orchestrator.py` — event dispatcher + state machine
- `agents/intake_agent.py` — upload → Whisper → Claude extraction
- Basic admin UI: client list, meeting upload, transcript viewer
- Celery workers

**Deliverable**: Upload recording → transcription → requirement extraction → viewable in admin.

### Phase 2: Proposal Pipeline (Weeks 4-5)
- Proposal Writer Agent, Pricing Engine (deterministic), QA Agent, Comms Agent
- Client portal: magic link auth, proposal viewer, approve/reject
- Proposal versioning

**Deliverable**: Auto-generated proposals → QA → client approves in portal.

### Phase 3: Project Management (Weeks 6-8)
- Planner Agent, PM Agent (scheduled + event-driven)
- Task board (Kanban) in admin, client request triage
- Client portal: project status, task progress
- Activity log + audit trail

**Deliverable**: Approved proposal → task breakdown → PM manages → client sees progress.

### Phase 4: n8n Workflow Builder (Weeks 9-11)
- Build Agent + template library + JSON validator
- n8n API integration (create, activate, test)
- QA Agent workflow review + smoke tests
- Workflow preview in portal

**Deliverable**: PM assigns task → Build Agent creates workflow → QA validates → deployed to n8n.

### Phase 5: Full Autonomy (Weeks 12-14)
- Error recovery, configurable autonomy levels
- Analytics dashboard, admin settings
- Follow-up request pipeline
- Meeting platform integrations (Zoom, Meet, Teams)

---

## Key Design Decisions

1. **Claude Agent SDK** for multi-agent orchestration
2. **Pricing is deterministic** — AI only scores complexity; pricing is rule-based
3. **Each agent invocation = ONE task** — no context sprawl
4. **QA Agent gates all client-facing outputs**
5. **Orchestrator never does work** — only routes and tracks
6. **n8n is the product, not the orchestration** — Celery/Redis for internal orchestration
7. **Template library** for n8n builder — Claude adapts templates, doesn't generate from scratch

---

## Verification Plan

1. **Unit tests**: Pricing engine, workflow JSON validator, agent context builders
2. **Integration tests**: Upload audio → verify extraction → verify proposal → verify tasks
3. **Agent tests**: Mock Claude responses, verify structured output
4. **n8n test**: Generate workflow JSON → push to n8n API → verify activation
5. **Portal E2E**: Playwright (login, view proposal, approve, submit request)
6. **Docker smoke**: `docker compose up` → all healthy → `/health` endpoints

---

## Phase 1 Files to Create

1. `docker-compose.yml`
2. `backend/pyproject.toml`
3. `backend/app/main.py`
4. `backend/app/config.py`
5. `backend/app/database.py`
6. `backend/app/models/*.py`
7. `backend/app/agents/base.py`
8. `backend/app/agents/orchestrator.py`
9. `backend/app/agents/intake_agent.py`
10. `backend/app/agents/prompts/intake.py`
11. `backend/app/services/transcription.py`
12. `backend/app/workers/celery_app.py`
13. `frontend/` — Next.js scaffold with shadcn/ui
