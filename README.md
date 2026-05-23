# ops-automation-starter

Event-driven ops automation starter kit.

**Goal:** demonstrate *operability-first* automation: idempotency, retries, correlation IDs, and an audit log.

## What this repo is
- A minimal but serious starter for internal automation services
- A reference implementation of production patterns

## What it includes (v0 scaffold)
- `apps/api/` (placeholder)
- `apps/worker/` (placeholder)
- `infra/docker-compose.yml` (placeholder)
- `docs/architecture.md` + `docs/runbook.md`

## Design principles
- Retriable by default
- Idempotent side effects
- Observable: structured logs + correlation IDs

## License
MIT.
