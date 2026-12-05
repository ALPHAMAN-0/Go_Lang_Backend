# 5. Building block view

This section shows the repository as building blocks: the exercise folders and, inside the Transaction Module, its files. The diagrams are in the C4 pages.

## Level 1: exercise folders

Whitebox of the whole repository. Diagram: [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Connection Demo | Opens, pings and uses a PostgreSQL connection with plain SQL | `2) Backend/Database Connection D&P/main.go` |
| SQL CRUD Exercises | Hand-written CRUD for users and phones (`1) SQL`), and sqlc-generated CRUD for users and phones (`4) SQLC`) | `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/sqlc/user.sql.go` |
| Transaction Module | Accounts, entries and transfers with sqlc, `TransferTx` and tests. The main working example | `2) Backend/Go_Transaction/db/sqlc/store.go` |
| Redis Demo | Set, get, expiry and delete with go-redis | `2) Backend/Redis/redis_go_test/main.go` |
| Random Data Tests | Random data helpers and database tests for users and phones | `2) Backend/Unit Testing random data/files/random.go` |
| Migration Notes | Notes on golang-migrate. No code | `2) Backend/Write & Run Database Migration/learn.md` |
| Roadmap | Learning plan and checklist. No code | `README.md`, `go_learning_roadmap.json` |

The building blocks have no imports between them. Most exercises have their own module. The random data folder has none (see [ADR-0006](../04-adr/0006-keep-each-exercise-an-independent-go-module.md) and [arc42 §11](11-risks-and-technical-debt.md), R4).

## Level 2: Transaction Module

Only the Transaction Module is shown at this level. It is the largest exercise. Diagram: [C4 Level 3: Component](../03-c4-model/03-component.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Query Files | Named queries for accounts, entries and transfers | `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/query/entry.sql`, `2) Backend/Go_Transaction/db/query/transfer.sql` |
| Migration Files | Schema for accounts, transfers and entries | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.down.sql` |
| Generated Queries | Typed query methods and model structs, marked "DO NOT EDIT" | `2) Backend/Go_Transaction/db/sqlc/account.sql.go`, `2) Backend/Go_Transaction/db/sqlc/entry.sql.go`, `2) Backend/Go_Transaction/db/sqlc/transfer.sql.go`, `2) Backend/Go_Transaction/db/sqlc/models.go`, `2) Backend/Go_Transaction/db/sqlc/db.go` |
| Store | Wraps the generated queries and the database handle. Runs `TransferTx` in one transaction | `2) Backend/Go_Transaction/db/sqlc/store.go` |
| Store Tests | `TestMain` opens the database, `TestTransferTx` runs five concurrent transfers, and helpers create random accounts | `2) Backend/Go_Transaction/db/sqlc/main_test.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/sqlc/account_test.go` |

An empty file, `2) Backend/Go_Transaction/db/migration/001_init.sql`, sits next to the migration pair. See [arc42 §11](11-risks-and-technical-debt.md), R5.

**Important interfaces:** the tests call `Store.TransferTx`. The generated `Queries` type is the boundary to PostgreSQL.

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Database Connection D&P/main.go`, `2) Backend/Redis/redis_go_test/main.go`, `2) Backend/Unit Testing random data/files/random.go`
