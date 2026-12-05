# 4. Solution strategy

Each row names a key choice, the evidence in the code, and the ADR that records it. Where no ADR exists, the row says why.

| Topic | Choice | Evidence | Record |
|-------|--------|----------|--------|
| Language | Go 1.26.2 | Module files | No ADR: the language is the subject of the repository |
| Relational store | PostgreSQL | Compose files, lib/pq in the module files | [ADR-0002](../adr/0002-use-postgresql-as-relational-database.md) |
| Data access code | sqlc generated code, plus hand-written database/sql exercises | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go` | [ADR-0003](../adr/0003-use-sqlc-for-data-access-code.md) |
| Money transfers | One database transaction through the `execTx` helper | `2) Backend/Go_Transaction/db/sqlc/store.go` | [ADR-0004](../adr/0004-run-transfers-in-a-database-transaction.md) |
| Schema changes | golang-migrate, numbered up and down SQL files | Makefile migrate targets | [ADR-0005](../adr/0005-use-golang-migrate-for-schema-changes.md) |
| Repository layout | One Go module per exercise folder (the unit testing folder is the exception) | Module files in the exercise folders | [ADR-0006](../adr/0006-keep-each-exercise-an-independent-go-module.md) |
| Cache and key expiry | Redis with go-redis, one demo program | `2) Backend/Redis/redis_go_test/main.go` | No ADR: a single demo program |
| Tests | testify `require` and a `TestMain` that opens the real database | `2) Backend/Go_Transaction/db/sqlc/main_test.go` | No ADR: inferred from code |

## Structure in one sentence

The repository is a set of independent exercises. Each exercise shows one topic, and the Go_Transaction exercise combines sqlc, migrations and transactions into the main working example.
