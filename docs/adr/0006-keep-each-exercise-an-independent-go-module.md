# ADR-0006: Keep each exercise an independent Go module

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds several exercises under `2) Backend/`. Most exercise folders have their own module file and their own dependency file. The repository root has no module file. The code found no import from one exercise module into another. The roadmap and the exercise notes describe each exercise as a separate topic.

## Decision
Each exercise folder is its own Go module, with its own module file and dependency file.

## Alternatives Considered

### Alternative 1: One module at the repository root
- **Pros**: One dependency list. One place to run `go test`.
- **Cons**: (inferred) Exercises would share dependencies and package names.
- **Why not**: (inferred) The repository keeps the exercises apart, so each one can be run alone.

### Alternative 2: A Go workspace file
- **Pros**: (inferred) One command builds all modules.
- **Cons**: (inferred) One more file to keep in step.
- **Why not**: (inferred) Not used in the repository.

## Consequences

### Positive
- Each exercise runs on its own.
- Dependencies stay small and separate.

### Negative
- Connection code and dependencies are repeated across exercises. See risk R10 in [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).

### Risks
- The unit testing folder breaks this pattern. It has no module file and mixes two package names. See risk R4.
