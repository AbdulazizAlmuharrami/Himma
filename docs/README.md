# Documentation

Start at [../HANDOVER.md](../HANDOVER.md) if this project is new to you.

## Operating it — `handover/`

The entry point for running this rather than developing it.
[handover/README.md](handover/README.md) indexes it all; briefly:

| File | What |
|---|---|
| `handover/deploy.md` | Standing the stack up somewhere new, the proxy, TLS, backups |
| `handover/kubernetes.md` | The same stack on Kubernetes |
| `handover/env-matrix.md` | Every setting, **generated from the source** |
| `handover/capacity.md` | Sizing, and what the measurements do and do not mean |
| `handover/observability.md` | Logs, metrics, tracing one interview |
| `handover/security.md` | Threat model, personal data map, OWASP review |
| `handover/runbooks/` | Nine procedures, each executed once when written |

## How it is built — `architecture/`

- `system-context.md` — the four processes and the external services
- `system-architecture.md` — the repository and the runtime
- `voice-sequence.md` — apply → interview → finalize, as sequence diagrams
- `interview-state-machine.md` — the interview phases and what each allows

## Why it is built that way — `adr/`

Thirteen architecture decision records. Read these before reversing
something that looks arbitrary; most of them exist because the obvious
approach was tried and failed.

## Reference — `technical/`

`technology-stack.md` · `api-boundaries.md` · `data-model.md` *(generated)* ·
`environment.md` · `livekit-architecture.md` · `testing-strategy.md`

## Product decisions

[CURRENT_DECISIONS.md](CURRENT_DECISIONS.md) is **authoritative** for what
has been decided — and, in its last section, for what has not. Anything
listed there as unresolved is genuinely open: implementing against an
assumed answer will produce rework.

## The rest

| File | What |
|---|---|
| `API_REFERENCE.md` | The HTTP API |
| `LOCAL_DEMO_SETUP.md` | Exact local startup, three terminals, in order |
| `BASELINE_SCHEMA.md` | The original schema, kept as a historical snapshot |
| `proctoring-architecture.md` | Fullscreen enforcement, recording, integrity events |
| `tts-provider-switching.md` | Switching the speech provider |
| `data-flow-diagram.md` | Level 0/1 data-flow specification |
| `architecture-overview.md` | Stack and topology narrative — see the note in it about deployment, which `handover/deploy.md` supersedes |
| `high-level-overview-nontechnical.md` | For non-technical stakeholders |
| `people-hub-integration-dfd.md` | A proposed HRIS integration — design only, nothing built |
| `e_and_visual_identity_prototype_report.md` | Brand and UI direction |

## Two things generated from the source

`handover/env-matrix.md` and `technical/data-model.md` are produced by
`scripts/generate_docs.py`, and a test fails when they drift from the code
or when a setting has no docstring. Edit the code, then run `make docs`.
Do not hand-edit them.

## A note on development history

Documents describing *how this system came to be* — phase plans, hardening
rounds, design audits — are deliberately not in this repository. They
recorded work that is finished, and keeping them would have buried the
documentation above.

Some code comments reference them by name. Where that happens, the reasoning
itself is in the comment; you are not missing context you need to work on
the file.
