# Himma — AI Interview Platform

A voice-AI interview platform. HR defines a job and an ordered interview
(verbal, coding and multiple-choice sections); candidates join by invitation
or public link; an AI agent conducts a live spoken interview; the system
produces a scored evaluation against criteria HR configured, and ranks
candidates for that job.

> **New to this project? Read [HANDOVER.md](HANDOVER.md) first.** It covers
> what the system is wired to, what you must replace with your own accounts,
> what you can swap out, and what is genuinely unfinished.

## Architecture

| Part | Stack | Port (dev) |
|---|---|---|
| **Frontend** | React 19 · TypeScript · Vite | 5174 |
| **Backend** | Python 3.13 · FastAPI · SQLAlchemy (async) · Alembic | 8001 |
| **Agent worker** | Python 3.13 · `livekit-agents` | none (outbound only) |
| **Database** | PostgreSQL 15 | 5432 |

External services: **Supabase** (auth + CV storage) · **LiveKit** (real-time
audio and recording) · **Groq** (LLM, speech-to-text, text-to-speech) ·
**S3-compatible storage** (recordings).

## Repository layout

| Path | What |
|---|---|
| `frontend/` | Admin panel, candidate entry, and the live interview workspace |
| `backend/backend/` | FastAPI app (`backend.main:app`); migrations in `backend/alembic/` |
| `backend/tests/` | Backend test suite (runs against a disposable database) |
| `agent/agent/` | LiveKit worker (`python -m agent.main`), interview controller, voice adapter |
| `tests/legacy/` | Integration tests from earlier product phases, kept unchanged |
| `scripts/` | Operational scripts and the Windows task runner (`dev.ps1`) |
| `docs/` | Architecture, decisions, API reference, and `docs/handover/` for operations |
| `Documentation/` | Architecture and data-flow deliverables (Word, PDF, diagrams) |

Roughly 36 MB of `frontend/public/mediapipe/` is vendored MediaPipe runtime
and models, used by the camera-presence check during an interview. It is
committed on purpose so the feature works without a CDN at runtime.

## Prerequisites

- **Python 3.13** (`.python-version`), **Node 22** (`frontend/.nvmrc`), Docker
- Accounts for Supabase, LiveKit and Groq

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r backend/requirements.txt -r agent/requirements.txt -r requirements-dev.txt
cd frontend && npm ci && cd ..
```

Copy `.env.example` to `.env` and `frontend/.env.example` to
`frontend/.env`, then fill them in. `backend/.env.example` and
`agent/.env.example` document exactly what each service reads;
[docs/handover/env-matrix.md](docs/handover/env-matrix.md) is the generated
reference for every setting.

> The backend **refuses to start** with a placeholder secret or a wildcard
> CORS origin outside local development. That is deliberate.

## Run it

Three terminals — see [docs/LOCAL_DEMO_SETUP.md](docs/LOCAL_DEMO_SETUP.md)
for the full walkthrough:

```bash
# 1 backend
cd backend && ../.venv/Scripts/uvicorn.exe backend.main:app --reload --port 8001
# 2 agent
cd agent && ../.venv/Scripts/python.exe -m agent.main dev
# 3 frontend  ->  http://localhost:5174
cd frontend && npm run dev
```

Or the whole stack in containers:

```bash
docker compose -f compose.prod.yaml up -d --build
```

## Test

```bash
docker compose up -d postgres-test     # disposable Postgres on 5433
python -m pytest                       # backend + agent + legacy
cd frontend && npm run typecheck && npx oxlint src && npm test
```

The suites never touch your real database: `conftest.py` substitutes a test
database, rebuilds the schema from the migration chain, and **refuses to run
against a Supabase host**.

`make <target>` (Linux/macOS) and `.\scripts\dev.ps1 <target>` (Windows)
wrap all of the above: `install`, `lock`, `upgrade`, `up`, `down`, `test`,
`lint`, `typecheck`, `migrate`, `ci`.

## Deploying and operating

**[docs/handover/](docs/handover/) is the entry point** for running this
rather than developing it.

| If you want to | Read |
|---|---|
| Stand it up somewhere new | [handover/deploy.md](docs/handover/deploy.md) |
| Put it on Kubernetes | [handover/kubernetes.md](docs/handover/kubernetes.md) |
| Look up any setting | [handover/env-matrix.md](docs/handover/env-matrix.md) *(generated)* |
| Size a deployment | [handover/capacity.md](docs/handover/capacity.md) |
| Find logs, metrics, request ids | [handover/observability.md](docs/handover/observability.md) |
| Threat model, personal data, erasure | [handover/security.md](docs/handover/security.md) |
| Fix something at 2am | [handover/runbooks/](docs/handover/runbooks/) |
| Swap a provider | [runbooks/add-provider-adapter.md](docs/handover/runbooks/add-provider-adapter.md) |

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) — conventions, frozen contracts,
migration policy, and what the CI gates check.
