# ADR-0002: Use PostgreSQL as the relational database

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The exercises need a relational store with transactions, foreign keys and unique constraints. Compose files start a PostgreSQL container on port 5432 in four folders. Every Go module that talks to the database imports the lib/pq driver. The migrations and SQL files use PostgreSQL types such as `BIGSERIAL` and `TIMESTAMPTZ`.

## Decision
We use PostgreSQL. We run it locally in Docker and connect to it with the lib/pq driver through database/sql.

## Alternatives Considered

### Alternative 1: MySQL
- **Pros**: (inferred) Widely used, with a large community.
- **Cons**: (inferred) Different SQL types and syntax from the existing files.
- **Why not**: (inferred) The repository does not compare the two. It uses PostgreSQL throughout.

### Alternative 2: SQLite
- **Pros**: (inferred) No server to run.
- **Cons**: (inferred) Does not match the server-based container workflow in the compose files.
- **Why not**: (inferred) Not evaluated in the repository.

## Consequences

### Positive
- The database enforces foreign keys, unique constraints and `CHECK` rules.
- Transactions behave the way the transaction exercise teaches.

### Negative
- Each exercise needs Docker or a local PostgreSQL server.
- Some exercises use `postgres:latest` and others use `postgres:15`.

### Risks
- Connection strings with passwords are stored in source and config. See [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md), risk R1.
