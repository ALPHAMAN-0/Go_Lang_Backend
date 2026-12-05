# 5. Building block view

## Level 1: exercise folders

```mermaid
flowchart TD
    subgraph B["2) Backend exercises"]
        A1["Database Connection D and P"]
        A2["Generate CRUD Golang Code From SQL"]
        A3["Go_Transaction"]
        A4["Redis"]
        A5["Unit Testing random data"]
        A6["Write and Run Database Migration"]
    end
    R["Roadmap README"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Database Connection D&P | Opens, pings and uses a PostgreSQL connection with plain SQL | `2) Backend/Database Connection D&P/main.go` |
| Generate CRUD Golang Code From SQL | Hand-written CRUD for users and phones (1) SQL), and sqlc-generated CRUD for users and phones (4) SQLC) | `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/sqlc/user.sql.go` |
| Go_Transaction | sqlc-based accounts, entries and transfers, with `TransferTx` | `2) Backend/Go_Transaction/db/sqlc/store.go` |
| Redis | Set, get, expiry and delete with go-redis | `2) Backend/Redis/redis_go_test/main.go` |
| Unit Testing random data | Random data helpers and database tests for users and phones | `2) Backend/Unit Testing random data/files/random.go` |
| Write and Run Database Migration | Notes on golang-migrate. No code. | `2) Backend/Write & Run Database Migration/learn.md` |
| Roadmap | Learning plan and checklist | `README.md`, `go_learning_roadmap.json` |

The Roadmap block has no code. The other blocks have no imports between them. Most exercises have their own module. The unit testing folder has none (see [ADR-0006](../adr/0006-keep-each-exercise-an-independent-go-module.md)).

## Level 2: Go_Transaction

Only Go_Transaction is shown at level 2. It is the largest exercise. The other exercises are small enough for level 1.

```mermaid
flowchart TD
    Q["Query SQL files"]
    M["Migration SQL files"]
    G["Generated Queries code"]
    S["Store with TransferTx"]
    T["Tests"]
    Q -->|"sqlc generate"| G
    M -->|"schema for sqlc"| G
    G --> S
    S --> T
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Query SQL files | Named queries for accounts, entries and transfers | `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/query/entry.sql`, `2) Backend/Go_Transaction/db/query/transfer.sql` |
| Migration SQL files | Schema for accounts, transfers and entries | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.down.sql` |
| Generated code | Typed query methods and model structs, marked "DO NOT EDIT" | `2) Backend/Go_Transaction/db/sqlc/account.sql.go`, `2) Backend/Go_Transaction/db/sqlc/entry.sql.go`, `2) Backend/Go_Transaction/db/sqlc/transfer.sql.go`, `2) Backend/Go_Transaction/db/sqlc/models.go`, `2) Backend/Go_Transaction/db/sqlc/db.go` |
| Store | Wraps the generated queries and the database handle. Runs `TransferTx` in one transaction. | `2) Backend/Go_Transaction/db/sqlc/store.go` |
| Tests | `TestMain` opens the database, `TestTransferTx` runs five concurrent transfers, and helpers create random accounts | `2) Backend/Go_Transaction/db/sqlc/main_test.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/sqlc/account_test.go` |

An empty file, `2) Backend/Go_Transaction/db/migration/001_init.sql`, sits next to the migration pair. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R5.
