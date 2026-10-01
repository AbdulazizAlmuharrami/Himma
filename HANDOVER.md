# Handover

**Read this first.** It describes what this system is, what it is wired to
today, what you must replace to run it yourself, what you can swap, and
what is genuinely unfinished.

Written to be honest rather than flattering. Where something is incomplete
or unverified, it says so.

---

## 1. What this is

**Himma / Path2Hire** — a voice-AI interview platform. HR defines a Job and
an ordered interview (verbal, coding and multiple-choice sections);
candidates join by invitation or public link; an AI agent conducts a live
spoken interview; the system produces a scored evaluation against criteria
HR configured, and ranks candidates for that job.

Four moving parts:

| Part | Stack | Runs as |
|---|---|---|
| **Frontend** | React 19, TypeScript, Vite | Static bundle behind nginx |
| **Backend** | Python 3.13, FastAPI, SQLAlchemy (async), Alembic | Container |
| **Agent worker** | Python 3.13, `livekit-agents` | Container, no inbound ports |
| **Database** | PostgreSQL 15 | Managed service expected |

The backend and the agent deploy **separately** and talk over a small
internal HTTP contract. They are never guaranteed to be the same version,
which is why that contract is treated as frozen.

Start with [docs/architecture/system-context.md](docs/architecture/system-context.md)
for the whole picture, and
[docs/architecture/voice-sequence.md](docs/architecture/voice-sequence.md)
for how one interview actually flows.

---

## 2. What you must replace

Nothing here works without accounts of your own. All of it is configured by
environment variable — no code change needed.

| Service | Used for | Required? |
|---|---|---|
| **PostgreSQL 15** | All application data | **Yes.** Any Postgres. |
| **Supabase** | Authentication **and** CV file storage | **Yes** — see the caveat in §4 |
| **LiveKit** | Real-time audio and interview recording | **Yes** for live interviews |
| **Groq** | The LLM, speech-to-text and text-to-speech | **Yes** for live interviews |
| **S3-compatible storage** | Recording files (Cloudflare R2 today) | Yes if you keep recordings |
| **Email provider** | Candidate invitations | **Not configured — see §5** |

Every setting is documented in
[docs/handover/env-matrix.md](docs/handover/env-matrix.md), which is
**generated from the source**, with a test that fails if it drifts. The
`.env.example` files at the repository root and in `backend/`, `agent/` and
`frontend/` list what each service reads.

**The system refuses to start with a placeholder secret, an empty agent
secret, or a wildcard CORS origin, outside local development.** That refusal
is deliberate: a misconfigured deployment stops rather than quietly serving.

---

## 3. How to run it

**Locally**, see [README.md](README.md) and
[docs/LOCAL_DEMO_SETUP.md](docs/LOCAL_DEMO_SETUP.md).

**As a deployable stack:**

```bash
cp .env.example .env     # then fill it in
docker compose -f compose.prod.yaml up -d --build
```

That builds all three images and starts them in order: migrations run and
must exit cleanly, then the backend must pass its readiness check, then the
agent and web containers start. Nothing is pulled from a registry — the
images build from this repository.

[docs/handover/deploy.md](docs/handover/deploy.md) covers the proxy, TLS,
backups and upgrades. [docs/handover/kubernetes.md](docs/handover/kubernetes.md)
maps the same stack onto Kubernetes.

**The stack does not terminate TLS**, and both published ports bind to
loopback on purpose. Put your own proxy in front.

---

## 4. How portable is it, honestly

**Cloud-portable: yes.** Containers with nothing hosting-specific. It runs
on any Docker host or Kubernetes cluster. There is no Vercel, Render,
Lambda or App Service coupling anywhere.

**Vendor-portable: mostly.** Six concerns sit behind provider interfaces
with a written swap procedure
([docs/handover/runbooks/add-provider-adapter.md](docs/handover/runbooks/add-provider-adapter.md)):

| Concern | Today | Swappable |
|---|---|---|
| LLM / speech | Groq | Yes |
| Object storage | S3 / Supabase | Yes |
| Real-time media | LiveKit | Yes |
| Email | none (console) | Yes — and must be |
| Notifications | console | Yes |
| Background jobs | PostgreSQL | Yes |
| Database | PostgreSQL | Any Postgres |
| **Authentication** | **Supabase Auth** | **No — see below** |

### Authentication is a fixed dependency

Supabase Auth is **not** behind an interface. It runs through
`backend/backend/core/security.py`, `core/config.py`, `api/deps.py`, the
`supabase_user_id` column on candidate profiles, and the frontend's
`lib/supabase.ts`. **Replacing it is a project, not a setting.**

This does not block a cloud migration — Supabase is a SaaS callable from
anywhere, so the containers still move freely. It blocks a *vendor*
migration. If that is a requirement, the work is an `auth` interface shaped
like the six above, plus a migration for the profile column. Plan it as its
own piece of work.

### One caveat on the interfaces that do exist

Each has exactly **one** real implementation. They are exercised by tests
against fakes, which proves the seam is honoured — not that a second vendor
drops in cleanly. Expect to discover details when you write the second one.

---

## 5. What is missing or unfinished

Stated plainly. None of this is hidden behind a "TODO" in the code.

### Blocks a real candidate today

- **No email provider is configured.** Invitations are written to the
  console, not sent. The public-link path works; the personalised
  invitation path does not reach a human. An `email` interface exists with a
  no-op implementation — supply a real one.
- **Nobody has ever conducted a live spoken interview on this code.** Every
  automated check passes, and the voice loop has never been exercised
  end-to-end by a person. Treat the live interview path as *untested in
  practice*, and budget time for it.

### Known incomplete

- **The cutover is not done.** The system still supports an older,
  pre-rework path: `InterviewSession.definition_id` is nullable and
  `InterviewConfiguration` still exists. Nothing forces every interview
  through Job → Definition → Invitation yet. Removing that path is a
  deliberate, breaking change — do it once you have verified a full cycle in
  production.
- **Retention is undecided, so nothing is ever deleted.** Recordings and
  transcripts accumulate. A purge job exists and is **switched off** because
  the policy was never set. There is a working erasure endpoint for a single
  candidate. See [docs/handover/security.md](docs/handover/security.md).
- **Capacity per agent worker is unmeasured.** How many interviews one
  worker can run at once is not known and cannot be derived from this
  repository — it needs a staging LiveKit project and real spend. The
  procedure is in [docs/handover/capacity.md](docs/handover/capacity.md).
  The HTTP numbers in that file measure the machine they were taken on, not
  the application; do not size a deployment from them.
- **Open product decisions** are listed in
  [docs/CURRENT_DECISIONS.md](docs/CURRENT_DECISIONS.md) under
  "Still unresolved" — invitation expiry, retakes, editing a published
  interview, multiple admin users. Implementing against them without
  deciding first will produce rework.

### Deliberate constraints, not defects

- **Phones cannot take the live interview.** iOS Safari cannot put the
  document in full screen at all, and Android drops out of it whenever the
  keyboard appears — and the integrity monitoring depends on full screen.
  Phones are detected and shown a clear "use a laptop" screen *before* the
  start button. Entry, CV upload and results all work on a phone. The
  reasoning is in `docs/CURRENT_DECISIONS.md`.
- **Coding questions are gated on touch devices** for the same class of
  reason — a code editor driven by a soft keyboard is not usable.
- **Coding answers are evaluated by the LLM, not executed.** There is no
  sandbox. That was an explicit scope decision.

### Smaller, recorded

- A burst the rate limiter allows can exceed the database's own connection
  ceiling. It answers `503` with `Retry-After` rather than failing opaquely,
  but the two numbers should be chosen together per deployment.
- The dependency lock files are compiled on Windows, so the Linux images
  omit `uvloop` and carry `colorama`. Both are optional and harmless.
  Recompiling on Linux is **not** a safe fix: it produces a lock with no
  platform markers that cannot be installed on Windows at all.
- Sixteen frontend lint warnings, all pre-existing and all non-blocking.

---

## 6. What is solid

So the list above is read in proportion.

- **534 automated tests** — 488 backend, agent and integration, 61 frontend
  unit, plus a screenshot harness covering 10 routes at 7 viewports in both
  text directions.
- **CI runs on every push** with no secrets: lint, types, tests, coverage,
  production build, both container images, migrations applied **and
  reversed** on a fresh database, dependency advisories, lock-file
  compatibility, and documentation drift.
- **Configuration fails closed.** Placeholder secrets and wildcard CORS stop
  the process outside local development.
- **Structured logging** with a request ID on every line, correlated across
  the backend and the agent, plus Prometheus metrics. See
  [docs/handover/observability.md](docs/handover/observability.md).
- **Nine runbooks**, each executed once against a real stack when written —
  stuck interviews, stuck background jobs, provider outages, secret
  rotation, restores, migrations.
- **Arabic and English throughout**, including full right-to-left layout.
- **Generated documentation that cannot silently rot** — the environment
  matrix and data model are produced from the source, and the build fails
  when they drift.

---

## 7. Where to look

| You want | Go to |
|---|---|
| Run it locally | [README.md](README.md), [docs/LOCAL_DEMO_SETUP.md](docs/LOCAL_DEMO_SETUP.md) |
| Deploy it | [docs/handover/deploy.md](docs/handover/deploy.md) |
| Kubernetes | [docs/handover/kubernetes.md](docs/handover/kubernetes.md) |
| Every setting | [docs/handover/env-matrix.md](docs/handover/env-matrix.md) *(generated)* |
| Fix something at 2am | [docs/handover/runbooks/](docs/handover/runbooks/) |
| Threat model, personal data, erasure | [docs/handover/security.md](docs/handover/security.md) |
| Logs, metrics, tracing a session | [docs/handover/observability.md](docs/handover/observability.md) |
| How the system is put together | [docs/architecture/](docs/architecture/) |
| Why it is built that way | [docs/adr/](docs/adr/) |
| Product decisions that still bind | [docs/CURRENT_DECISIONS.md](docs/CURRENT_DECISIONS.md) |
| The API | [docs/API_REFERENCE.md](docs/API_REFERENCE.md) |
| Conventions and CI gates | [CONTRIBUTING.md](CONTRIBUTING.md) |

---

## 8. A note on the code comments

This codebase comments **why**, not what, and some comments reference
documents from its development history — phase plans, hardening rounds,
design audits. Those documents are not in this repository: they describe how
the system got here, not how it works, and were left out so the
documentation you do have is all current.

Where a comment cites one, the reasoning itself is in the comment. You are
not missing anything you need in order to work on the file.
