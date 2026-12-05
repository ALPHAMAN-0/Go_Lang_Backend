# Architecture Decision Records

This folder records the significant technical decisions of Go_Lang_Backend in the [MADR](https://adr.github.io/madr/) 4.0 format: one file per decision, numbered, never deleted. Accepted records are not rewritten. A later decision supersedes an earlier one with a new record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-postgresql-as-relational-database.md) | Use PostgreSQL as the relational database | accepted | 2026-05-01 |
| [0003](0003-use-sqlc-for-data-access-code.md) | Use sqlc to generate data access code | accepted | 2026-05-02 |
| [0004](0004-run-transfers-in-a-database-transaction.md) | Run money transfers in a database transaction | accepted | 2026-05-27 |
| [0005](0005-use-golang-migrate-for-schema-changes.md) | Use golang-migrate with numbered SQL files | accepted | 2026-05-01 |
| [0006](0006-keep-each-exercise-an-independent-go-module.md) | Keep each exercise an independent Go module | accepted | 2026-05-01 |

Dates of 0002 to 0006 are the earliest git evidence for each decision. ADR-0001 is dated when this set was written.

The blank template is in [template.md](template.md). The decisions are also listed in [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it to the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
