---
status: accepted
date: 2026-05-01
decision-makers: project maintainers
---

# Use golang-migrate with numbered SQL files

## Context and Problem Statement

The schema changes over time. Running SQL by hand leaves no version history and is hard to repeat on another machine. How should schema changes be stored and applied?

## Decision Drivers

* Every schema change must have a version and a way back.
* The same files should serve the migration tool and sqlc.
* The steps must be repeatable with Makefile targets.

## Considered Options

* golang-migrate CLI with numbered up and down SQL files
* Running SQL by hand
* Auto-migration from Go structs

## Decision Outcome

Chosen option: "golang-migrate CLI with numbered up and down SQL files", because the Makefile `migrateup` and `migratedown` targets call the `migrate` CLI on `db/migration/`, and the sqlc configuration reads the same folder as its schema source.

### Consequences

* Good, because the same files drive the migration tool and sqlc.
* Good, because each change has an up file and a down file.
* Bad, because the `migrate` CLI must be installed separately. The migration note says to use Homebrew.
* Bad, because the numbering is mixed: an empty file, `2) Backend/Go_Transaction/db/migration/001_init.sql`, sits next to the `000001` pair. See [arc42 §11, risk R5](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because not every exercise uses it. The connection demo and the `1) SQL` exercise create tables in code or in an init script.

### Confirmation

The `migrateup` and `migratedown` targets in `2) Backend/Go_Transaction/Makefile` call `migrate -path db/migration`. The `sqlc.yaml` schema path points at the same folder. A new schema change should add an up and a down file with the next number.

## Pros and Cons of the Options

### Running SQL by hand

* Good, because no tool needs installing.
* Bad, because there is no version history, and the migration exercise note says manual changes are error-prone.

### Auto-migration from Go structs

* Good, because no SQL files need writing (inferred).
* Bad, because the schema would be hidden in Go code, and sqlc reads SQL schema files (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.down.sql`, `2) Backend/Write & Run Database Migration/learn.md`. The earliest git evidence is commit `0dafb9e` (2026-05-01), which first mentions `migrate`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
