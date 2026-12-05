# 4. Solution strategy

This section lists the main technology choices and how the repository is split. Each choice links to the decision that records it.

The repository is a set of independent exercises. Each exercise shows one topic, and the Transaction Module combines sqlc, migrations and transactions into the main working example.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Relational store | PostgreSQL, run in Docker | [ADR-0002](../04-adr/0002-use-postgresql-as-relational-database.md) |
| Typed data access | sqlc generates Go code from SQL query files. The `1) SQL` exercise keeps hand-written `database/sql` code for comparison | [ADR-0003](../04-adr/0003-use-sqlc-for-data-access-code.md) |
| All-or-nothing money transfers (NFR-01) | `TransferTx` runs all five steps in one transaction through `execTx` | [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md) |
| Repeatable schema changes (NFR-03) | golang-migrate with numbered up and down SQL files, driven by Makefile targets | [ADR-0005](../04-adr/0005-use-golang-migrate-for-schema-changes.md) |
| Each exercise runs alone | One Go module per exercise folder (the random data folder is the exception) | [ADR-0006](../04-adr/0006-keep-each-exercise-an-independent-go-module.md) |
| Key expiry | Redis with go-redis, one demo program | No ADR: a single demo program |
| Local setup | Docker Compose files and Makefile targets | No ADR: the Makefile is the runbook (see [arc42 §7](07-deployment-view.md)) |
| Testing | testify `require` and a `TestMain` that opens the real database | No ADR: visible in `2) Backend/Go_Transaction/db/sqlc/main_test.go` (inferred as a choice) |

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/go.mod`, `2) Backend/Redis/redis_go_test/main.go`, `2) Backend/Go_Transaction/db/sqlc/main_test.go`
