---
status: accepted
date: 2026-05-01
decision-makers: project maintainers
---

# Keep each exercise an independent Go module

## Context and Problem Statement

The repository holds several exercises under `2) Backend/`. Each one teaches one topic. Should they share one Go module at the repository root, or have one module each?

## Decision Drivers

* Each exercise must run on its own.
* Dependencies should stay small and separate.
* Exercises should not depend on one another's package names.

## Considered Options

* One module per exercise folder
* One module at the repository root
* A Go workspace file that lists all exercise modules

## Decision Outcome

Chosen option: "one module per exercise folder", because most exercise folders have their own `go.mod` and `go.sum`, the repository root has no module file, and no code imports one exercise module from another.

### Consequences

* Good, because each exercise runs on its own.
* Good, because dependencies stay small and separate. For example, the Redis exercise lists only go-redis and its indirect dependencies.
* Bad, because connection code and dependencies are repeated across exercises. See [arc42 §11, risk R10](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because the random data folder breaks the pattern: it has no module file and mixes two package names. See [arc42 §11, risk R4](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

Each `go.mod` under `2) Backend/` declares its own module name. A new exercise should add its own folder with its own `go.mod`. The backfill review found no import from one exercise module into another. That review read the module files and the main files, not every import line.

## Pros and Cons of the Options

### One module at the repository root

* Good, because there is one dependency list and one place to run `go test` (inferred).
* Bad, because the exercises would share dependencies and package names (inferred).

### A Go workspace file

* Good, because one command could build all modules (inferred).
* Bad, because it adds one more file to keep in step (inferred). The repository does not use one.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `2) Backend/Go_Transaction/go.mod`, `2) Backend/Database Connection D&P/go.mod`, `2) Backend/Redis/redis_go_test/go.mod`, `2) Backend/Unit Testing random data/files/` (no module file). The earliest git evidence is commit `0dafb9e` (2026-05-01), the first commit that adds a `go.mod`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
