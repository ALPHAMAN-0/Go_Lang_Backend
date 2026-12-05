---
status: accepted
date: 2026-05-01
decision-makers: project maintainers
---

# Use PostgreSQL as the relational database

## Context and Problem Statement

The exercises need a relational store with transactions, foreign keys and unique constraints. Which database should they use, and how should the Go code reach it?

## Decision Drivers

* Transactions, foreign keys and unique constraints must be available, because the transaction exercise depends on them.
* The local setup must be repeatable on a developer machine.
* The SQL files must use one dialect.

## Considered Options

* PostgreSQL
* MySQL
* SQLite

## Decision Outcome

Chosen option: "PostgreSQL", because the migrations and SQL files already use PostgreSQL types (`BIGSERIAL`, `TIMESTAMPTZ`), the compose files start a PostgreSQL container on port 5432, and every Go module that talks to the database imports the `lib/pq` driver.

### Consequences

* Good, because the database enforces foreign keys, unique constraints and `CHECK` rules (`2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`).
* Good, because transactions behave the way the transaction exercise teaches.
* Bad, because each exercise needs Docker or a local PostgreSQL server.
* Bad, because the exercises use different image tags: `postgres:latest` in one compose file and `postgres:15` in the others.
* Bad, because connection strings with passwords are written in source files. See [arc42 §11, risk R1](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

Each database-using exercise has a compose file or a `docker run` target that starts PostgreSQL. The module files list `github.com/lib/pq`. A new database engine would show up as a new driver in a module file and would need a new ADR.

## Pros and Cons of the Options

### MySQL

* Good, because it is widely used (inferred).
* Bad, because its SQL types and syntax differ from the existing files (inferred).

### SQLite

* Good, because it needs no server process (inferred).
* Bad, because it does not match the server-based container workflow in the compose files (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `2) Backend/Database Connection D&P/docker-compose.yml`, `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Go_Transaction/go.mod`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`. The earliest git evidence is commit `0dafb9e` (2026-05-01). The original reasoning was not recorded; points marked (inferred) are reconstructed. The repository does not compare the options; it uses PostgreSQL throughout.
