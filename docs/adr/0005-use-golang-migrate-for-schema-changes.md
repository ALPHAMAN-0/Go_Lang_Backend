# ADR-0005: Use golang-migrate with numbered SQL files

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The schema changes over time. The Makefiles in the Go_Transaction and 4) SQLC exercises have `migrateup` and `migratedown` targets that call the migrate CLI. The migration folders hold up and down SQL pairs. The sqlc configuration reads the same migration folder as its schema source. `2) Backend/Write & Run Database Migration/learn.md` explains that manual schema changes are error-prone and that versioned migrations are safer.

## Decision
We keep the schema as numbered `.up.sql` and `.down.sql` files, and apply them with the golang-migrate CLI.

## Alternatives Considered

### Alternative 1: Run SQL by hand
- **Pros**: No tool to install.
- **Cons**: No version history. Hard to repeat on another machine.
- **Why not**: The migration exercise note says manual changes are error-prone.

### Alternative 2: Auto-migrate from Go structs
- **Pros**: (inferred) No SQL files to write.
- **Cons**: (inferred) The schema is hidden in Go code. sqlc needs SQL files.
- **Why not**: (inferred) Not used. sqlc reads SQL schema files.

## Consequences

### Positive
- The same files drive the migration tool and sqlc.
- Each change has an up and a down file.

### Negative
- The migrate CLI must be installed separately. The migration note says to use Homebrew.
- Not every exercise uses it. The connection and 1) SQL exercises create tables with `CREATE TABLE IF NOT EXISTS` in code or in an init script.

### Risks
- The numbering is mixed. An empty file, `2) Backend/Go_Transaction/db/migration/001_init.sql`, sits next to the `000001` pair. See risk R5 in [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
