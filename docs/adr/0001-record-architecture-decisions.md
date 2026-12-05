# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the day this record was written. The repository has no earlier dated evidence for it.

## Context
The repository makes several technical choices. These include the database, the query generator, the transaction design, the migration tool and the module layout. The reasons for these choices appear only in scattered notes, such as `2) Backend/Go_Transaction/Learn.md` and the learning notes in the exercise folders. Without a record, the reasons for each choice are hard to find.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`. Each file uses the Nygard format from adr.github.io.

## Alternatives Considered

### Alternative 1: No records
- **Pros**: No writing effort.
- **Cons**: The reasons for each choice are lost. New readers must guess them.
- **Why not**: The repository already contains several choices that need an explanation.

### Alternative 2: Notes in the README only
- **Pros**: One file to maintain.
- **Cons**: The README is a learning roadmap. Decisions would mix with the plan.
- **Why not**: (inferred) The README has a different purpose, so it is kept for the roadmap.

## Consequences

### Positive
- Each decision has one place to read it.
- Later changes can supersede a decision without rewriting history.

### Negative
- Authors must write a new file for each decision.

### Risks
- Records can drift if authors do not update them. The docs-as-code rules in `docs/README.md` ask for updates in the same pull request.
