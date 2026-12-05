# Architecture Decision Records

Each ADR records one architecture decision. The format is Nygard style, from adr.github.io. New ADRs use the next free number. Accepted ADRs are never rewritten. A later decision supersedes an earlier one with a new ADR.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-use-postgresql-as-relational-database.md) | Use PostgreSQL as the relational database | accepted | unknown |
| [0003](0003-use-sqlc-for-data-access-code.md) | Use sqlc to generate data access code | accepted | unknown |
| [0004](0004-run-transfers-in-a-database-transaction.md) | Run money transfers in a database transaction | accepted | unknown |
| [0005](0005-use-golang-migrate-for-schema-changes.md) | Use golang-migrate with numbered SQL files | accepted | unknown |
| [0006](0006-keep-each-exercise-an-independent-go-module.md) | Keep each exercise an independent Go module | accepted | unknown |

The blank template is in [template.md](template.md).

The ADRs were backfilled from the code on 2026-12-05. Their dates are `unknown` because the repository shows no decision dates.
