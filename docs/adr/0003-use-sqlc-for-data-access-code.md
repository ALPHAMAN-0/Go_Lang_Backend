# ADR-0003: Use sqlc to generate data access code

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Go has several ways to access a database. The repository compares them in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md` and in `2) Backend/Go_Transaction/Learn.md`. The Go_Transaction exercise uses sqlc. Its `sqlc.yaml` reads SQL from a query folder and a migration folder. The generated files carry the header "DO NOT EDIT" and name sqlc version 1.31.1. The 1) SQL exercise still uses hand-written database/sql code for comparison.

## Decision
We write SQL in query files and generate typed Go methods from them with sqlc.

## Alternatives Considered

### Alternative 1: Hand-written database/sql
- **Pros**: No code generation step. Each query is explicit. The 1) SQL exercise uses it.
- **Cons**: Manual row scanning. Mistakes appear only at run time.
- **Why not**: Kept as a comparison exercise. The Go_Transaction exercise uses sqlc. The learning note recommends sqlc for this project.

### Alternative 2: GORM
- **Pros**: Built-in CRUD, migrations, hooks and associations. The learning note lists these.
- **Cons**: Opaque SQL and extra overhead, according to the learning note.
- **Why not**: The learning note calls it an acceptable alternative for rapid prototyping. The repository does not use it.

### Alternative 3: sqlx
- **Pros**: Struct mapping on top of database/sql.
- **Cons**: SQL errors appear only at run time.
- **Why not**: The repository does not use it.

## Consequences

### Positive
- SQL errors appear when the code is generated, not at run time.
- The generated methods are typed.

### Negative
- Generated files must be regenerated with `sqlc generate` after each SQL change.
- Generated code is committed to the repository, so it can be out of date.

### Risks
- Generated code can drift from the SQL if nobody runs `sqlc generate`. No check in the repository catches this (inferred).
