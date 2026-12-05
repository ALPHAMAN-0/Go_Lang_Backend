# 9. Architecture decisions

This section lists the architecture decisions in the [ADR folder](../04-adr/README.md). Each record gives the decision, its options and its consequences.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-use-postgresql-as-relational-database.md) | Use PostgreSQL as the relational database | accepted | 2026-05-01 |
| [0003](../04-adr/0003-use-sqlc-for-data-access-code.md) | Use sqlc to generate data access code | accepted | 2026-05-02 |
| [0004](../04-adr/0004-run-transfers-in-a-database-transaction.md) | Run money transfers in a database transaction | accepted | 2026-05-27 |
| [0005](../04-adr/0005-use-golang-migrate-for-schema-changes.md) | Use golang-migrate with numbered SQL files | accepted | 2026-05-01 |
| [0006](../04-adr/0006-keep-each-exercise-an-independent-go-module.md) | Keep each exercise an independent Go module | accepted | 2026-05-01 |

The blank template is in [../04-adr/template.md](../04-adr/template.md). Dates of 0002 to 0006 are the earliest git evidence for each decision.

**Evidence:** `docs/04-adr/README.md`, `docs/04-adr/template.md`
