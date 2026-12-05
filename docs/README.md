# Go_Lang_Backend: documentation

Go_Lang_Backend is a collection of Go learning exercises for PostgreSQL, Redis, sqlc, database transactions, schema migrations and tests with random data. It is a 12-week roadmap plus small programs, not one deployed application. The main technology is Go 1.26.2 with PostgreSQL, Redis and Docker.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside `docs/` and were not changed by this set:

- [README.md](../README.md): the 12-week Go learning roadmap, with its progress checklist and a database schema section that is not yet filled in.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an earlier architecture note with unresolved "to verify" marks. [arc42](02-arc42/README.md) is the current description.
- [CLAUDE.md](../CLAUDE.md): notes for automated coding assistants, with unresolved "to verify" marks.
- [Instruction.md](../Instruction.md): a setup note for an automated writer. It is not a source for these docs.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `536e6bc` | Whole repository. Migrated the 2026-12-05 layout to the five pillars, re-checked against the code |
