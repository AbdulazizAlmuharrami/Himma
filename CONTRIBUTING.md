# Contributing

Conventions this codebase actually enforces. Most are backed by a test or a
CI gate, so breaking one shows up as a red build rather than a review
comment.

## Getting set up

See [README.md](README.md) for installation and running, and
[docs/LOCAL_DEMO_SETUP.md](docs/LOCAL_DEMO_SETUP.md) for the exact
three-terminal startup order.

```bash
make test        # pytest + vitest       (scripts/dev.ps1 test on Windows)
make lint        # ruff + oxlint
make ci          # everything CI runs, in CI's order, locally
```

## Naming

These entity names are fixed. Do not rename, abbreviate, or introduce
synonyms — several of them appear in the database, the API, the agent
protocol and the UI simultaneously, so a rename is never local:

`Job` · `InterviewDefinition` · `InterviewSection` · `InterviewQuestion` ·
`CandidateInterviewSession` · `Candidate` · `Evaluation` · `Score`

Two legacy names still exist and are deliberately left alone:
`InterviewConfiguration` and `InterviewSession`. They are retired by the
cutover work described in [HANDOVER.md](HANDOVER.md), not opportunistically.

One worked example of why this matters: the background job queue is called
`Task`, **not** `Job` — because `Job` already means the hiring role an
interview is for. Picking the obvious word would have collided with a
core domain entity.

## Frozen contracts

Three things are deliberately stable. They are not off-limits forever, but
changing them needs a considered decision rather than an incidental edit,
because other moving parts depend on their exact shape:

| What | Why |
|---|---|
| `agent/agent/interview/controller.py` | The interview state machine. Live sessions resume against it; a subtle change breaks interviews already in flight. |
| Every `/api/v1/internal/*` route | The contract between the backend and the LiveKit agent worker. The two deploy separately, so they are never guaranteed to be the same version. |
| `frontend/src/.../InterviewerCharacter.tsx` | Reused as-is. Its animation code is tuned and has no tests. |

`ruff.toml` and `.pre-commit-config.yaml` both exclude `controller.py` and
the legacy suites, so a linter never demands edits to files this rule
protects.

## Database migrations are additive

New tables and nullable columns. **Never a destructive rewrite in the same
change that adds a feature** — the two have different risk profiles and
want separate review.

CI runs `alembic upgrade head → downgrade -1 → upgrade head` against a
fresh database on every push, so a migration that cannot reverse fails the
build. Write the downgrade.

## Tests

- **A change with no covering test gets one first.** The suite is the only
  thing standing between a refactor and a silent regression.
- **Do not delete, move or rewrite an existing test without a deliberate
  decision**, including anything under `tests/legacy/`. Those encode
  behaviour from earlier product phases that nothing else records.
- **Flaky tests are defects.** A gate nobody trusts is worse than no gate.
  Fix the cause, do not retry.
- Tests must never need real credentials or reach a vendor. The suite runs
  against a disposable Postgres and fakes every provider. `conftest.py`
  refuses to run against a Supabase host at all.

```bash
make test-backend     # or test-agent, test-legacy
cd frontend && npm test
```

## What the CI gates actually check

Lint (ruff, oxlint) · typecheck (`strict: true`) · backend, agent and
legacy suites with coverage · frontend unit tests · production bundle
builds · both container images build · migrations apply and reverse ·
dependency advisories (`pip-audit`, `npm audit`) · lock files can be
installed together · generated documentation has not drifted.

**No secrets.** Every value in the workflow is a placeholder. If a job ever
needs a real credential, a test has started calling a vendor — fix the
test.

## Documentation that is generated

`docs/handover/env-matrix.md` and `docs/technical/data-model.md` are
**generated from the source** by `scripts/generate_docs.py`, and
`backend/tests/test_docs.py` fails when they drift or when a setting has no
docstring.

Edit the code, then run `make docs`. Do not hand-edit those two files, and
give every new setting a docstring — the build will tell you if you forget.

## Dependencies

`backend/requirements.in` and `agent/requirements.in` hold the top-level
dependencies; the `requirements.txt` files are compiled from them.
**Edit the `.in`, never the lock.**

```bash
make lock             # re-resolve after changing a .in — does NOT pull newer releases
make upgrade          # pull newer releases (backend lock)
make upgrade-agent    # the agent lock — see the warning below
```

Both locks install into one environment, so their shared transitive
dependencies must agree; the agent is compiled first and the backend is
constrained to its result. `backend/tests/test_requirements.py` fails on
the files in milliseconds if they drift apart.

> **`make upgrade-agent` needs a real interview afterwards.** The agent
> lock carries `livekit-agents` and `av`. The agent's tests run against
> fakes with no LiveKit server: they catch an import or signature break and
> cannot catch a voice regression. Bump those deliberately, then verify by
> conducting an actual spoken interview.

## Commit messages

Explain **why**, not what — the diff already shows what. Where a change
exists because of a measurement, a failure, or a decision, say so. Several
non-obvious behaviours in this codebase are only explained in the commit
that introduced them.
