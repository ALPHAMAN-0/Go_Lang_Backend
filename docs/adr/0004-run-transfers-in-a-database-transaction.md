# ADR-0004: Run money transfers in a database transaction

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
A transfer writes one transfer row, two entries and two balance updates. If one of these steps succeeds and a later step fails, the data would be wrong. `2) Backend/Go_Transaction/Learn.md` names this as the main lesson of the exercise. The `Store` type in `2) Backend/Go_Transaction/db/sqlc/store.go` embeds the generated queries and holds the database handle. Its `execTx` helper begins a transaction, runs the steps, and rolls back or commits.

## Decision
We run all five steps of `TransferTx` in one database transaction, through the `execTx` helper.

## Alternatives Considered

### Alternative 1: Separate statements with no transaction
- **Pros**: Simpler code.
- **Cons**: A failure in the middle leaves partial data.
- **Why not**: The learning note asks for all related actions to share one transaction.

### Alternative 2: Database stored procedure
- **Pros**: (inferred) The rule lives next to the data.
- **Cons**: (inferred) The logic moves out of Go, so the exercise teaches less Go.
- **Why not**: (inferred) Not used in the repository.

### Alternative 3: Explicit row locking in Go code
- **Pros**: (inferred) Guards the balance check against concurrent updates.
- **Cons**: (inferred) More code to write and test.
- **Why not**: (inferred) The repository does not lock rows. The balance check is missing altogether. See risk R2 in [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).

## Consequences

### Positive
- A failed transfer leaves no partial rows.
- The same pattern can wrap other multi-step writes.

### Negative
- The sender balance is not checked. The balance can go negative.
- The rollback path has no automated test.

### Risks
- Concurrent transfers can produce wrong balances if the balance rules are added without locking (inferred).
