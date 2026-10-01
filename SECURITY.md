# Security

## Reporting a vulnerability

Report privately to the repository owner. Please do not open a public issue
for anything exploitable.

## What this system holds

Personal data, including CVs, interview transcripts and audio/video
recordings of candidates. Treat any environment with real data accordingly.

[docs/handover/security.md](docs/handover/security.md) is the substantive
document: the threat model, a map of what personal data lives where and what
deletes it, the GDPR/PDPL posture, and an OWASP API Top 10 review with the
gaps named rather than glossed.

## Things worth knowing before you deploy

- **Configuration fails closed.** A placeholder secret, an empty agent
  secret, or a wildcard CORS origin stops the process outside local
  development. Do not work around this.
- **The stack does not terminate TLS.** Both published ports bind to
  loopback deliberately. Put your own TLS-terminating proxy in front.
- **API docs are off outside development.** `/docs`, `/redoc` and
  `/openapi.json` are not served when `ENVIRONMENT` is `staging` or
  `production`; the routes are removed, not hidden. `EXPOSE_API_DOCS`
  overrides this if you want them on a staging box.
- **Nothing is deleted automatically.** Recordings and transcripts
  accumulate: the retention policy was never decided and the purge job ships
  switched off. A working erasure endpoint exists for a single candidate.
  Decide retention before you hold real data for long.
- **Secrets live only in environment variables.** No credential is committed
  to this repository. `.env` files are ignored, and a pre-commit hook
  refuses to commit one.
- **Dependency advisories are a CI gate.** `pip-audit` and `npm audit` run
  on every push and fail the build on a runtime advisory. Because they
  consult a live database, a previously green commit can go red without any
  code change — that is the gate working, and the fix is to upgrade.

## Rotating credentials

[docs/handover/runbooks/rotate-secret.md](docs/handover/runbooks/rotate-secret.md).
