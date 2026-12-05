---
status: accepted
date: 2026-05-27
decision-makers: project maintainers
---

# Run money transfers in a database transaction

## Context and Problem Statement

A transfer writes one transfer row, two entries and two balance updates. If one step succeeds and a later step fails, the data becomes wrong. How should `TransferTx` group these steps?

## Decision Drivers

* A failed transfer must leave no partial rows.
* The rule must be easy to read in Go code.
* The same pattern should work for other multi-step writes.

## Considered Options

* One database transaction through an `execTx` helper
* Separate statements with no transaction
* A database stored procedure
* Explicit row locking in Go code

## Decision Outcome

Chosen option: "one database transaction through an `execTx` helper", because the `Store` type in `2) Backend/Go_Transaction/db/sqlc/store.go` runs all five steps of `TransferTx` inside one transaction. The helper rolls back when a step fails and commits otherwise.

### Consequences

* Good, because a failed transfer leaves no partial rows (by design; the rollback path has no automated test).
* Good, because the same `execTx` pattern can wrap other multi-step writes.
* Bad, because the sender balance is not checked. The balance can go negative. See [arc42 §11, risk R2](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because the transaction alone does not protect the balance check, so adding that check later needs row locking as well (inferred).

### Confirmation

`execTx` in `2) Backend/Go_Transaction/db/sqlc/store.go` calls `BeginTx`, `Rollback` and `Commit`. `TestTransferTx` in `2) Backend/Go_Transaction/db/sqlc/store_test.go` runs five concurrent transfers against a real database. A change to the transfer steps should keep them inside `execTx`.

## Pros and Cons of the Options

### Separate statements with no transaction

* Good, because the code is simpler.
* Bad, because a failure in the middle leaves partial data.

### Database stored procedure

* Good, because the rule would live next to the data (inferred).
* Bad, because the logic would move out of Go, so the exercise would teach less Go (inferred).

### Explicit row locking in Go code

* Good, because it would guard a balance check against concurrent updates (inferred).
* Bad, because it adds code to write and test (inferred). The repository does not lock rows; it has no `SELECT ... FOR UPDATE`.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/query/account.sql`. The earliest git evidence is commit `7690e18` (2026-05-27), the first commit that adds `TransferTx`. The learning note `2) Backend/Go_Transaction/Learn.md` names the atomicity lesson. The original reasoning was not recorded; points marked (inferred) are reconstructed. Related requirements: [FR-06 and NFR-01 in the RTM](../05-rtm/README.md).
