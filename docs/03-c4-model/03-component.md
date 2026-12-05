# C4 Level 3: Component, Transaction Module

This diagram opens the Transaction Module, the largest container. It shows its parts, the Makefile that drives them, and the external tools and database it uses. Developers read it. The other containers are small and have no component diagram: the Connection Demo, the Redis Demo and the SQL CRUD Exercises are single programs, and the Random Data Tests are a few test files (see [arc42 §5](../02-arc42/05-building-block-view.md)).

## Transaction Module

```mermaid
flowchart TB
    makefile["<b>Makefile</b><br/>[Component: GNU Make]<br/>Runs postgres, createdb, migrateup, sqlc and test targets"]
    subgraph txBoundary ["Transaction Module [Container: Go module]"]
        queryFiles["<b>Query Files</b><br/>[Component: SQL]<br/>Named queries for accounts, entries and transfers"]
        migrationFiles["<b>Migration Files</b><br/>[Component: SQL]<br/>Up and down schema for accounts, transfers and entries"]
        generated["<b>Generated Queries</b><br/>[Component: sqlc Go code]<br/>Typed query methods and model structs"]
        store["<b>Store</b><br/>[Component: Go]<br/>Runs TransferTx inside one transaction through execTx"]
        storeTests["<b>Store Tests</b><br/>[Component: Go, testify]<br/>TestMain opens the database; TestTransferTx runs five transfers"]
    end
    pg[("<b>PostgreSQL</b><br/>[Container: PostgreSQL]<br/>Stores accounts, entries and transfers")]
    sqlcC["<b>sqlc CLI</b><br/>[External System]<br/>Generates Go code"]
    migrateC["<b>migrate CLI</b><br/>[External System]<br/>Applies migration files"]

    makefile -->|"Calls sqlc generate<br/>[make sqlc]"| sqlcC
    makefile -->|"Calls migrate with DB_URL<br/>[make migrateup]"| migrateC
    queryFiles -->|"Read by sqlc generate"| generated
    migrationFiles -->|"Schema read by sqlc generate"| generated
    generated -->|"Provides typed queries to"| store
    store -->|"Runs five steps in one transaction<br/>[SQL/TCP, lib/pq]"| pg
    storeTests -->|"Calls TransferTx and checks results"| store
    storeTests -->|"Opens the test database in TestMain<br/>[SQL/TCP, lib/pq]"| pg
    migrateC -->|"Applies up and down files<br/>[SQL/TCP]"| pg

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class pg c4container
    class makefile,queryFiles,migrationFiles,generated,store,storeTests c4component
    class sqlcC,migrateC c4external
    style txBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Makefile | Component | GNU Make | Wraps postgres, createdb, dropdb, migrateup, migratedown, sqlc, test and stopdb | `2) Backend/Go_Transaction/Makefile` |
| Query Files | Component | SQL with sqlc annotations | Named queries: `CreateAccount`, `GetAccount`, `ListAccounts`, `UpdateAccountBalance`, `DeleteAccount`, and the entry and transfer queries | `2) Backend/Go_Transaction/db/query/` |
| Migration Files | Component | SQL, golang-migrate | Creates `accounts`, `transfers` and `entries` with `CHECK (amount > 0)` on transfers | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.down.sql` |
| Generated Queries | Component | sqlc v1.31.1 Go code | Typed methods and model structs. Marked "DO NOT EDIT" | `2) Backend/Go_Transaction/db/sqlc/` |
| Store | Component | Go, `database/sql` | `Store` wraps the queries and the database handle. `TransferTx` runs the five steps, and `execTx` begins, rolls back or commits | `2) Backend/Go_Transaction/db/sqlc/store.go` |
| Store Tests | Component | Go, testify `require` | `TestMain` opens the database. `TestTransferTx` runs five goroutines, each making one transfer | `2) Backend/Go_Transaction/db/sqlc/main_test.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/sqlc/account_test.go` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Makefile | sqlc CLI | Regenerates the Go code | `sqlc generate` |
| Makefile | migrate CLI | Applies or rolls back migrations | `migrate -path db/migration -database "$(DB_URL)"` |
| Query Files | Generated Queries | Are read by sqlc | `sqlc generate` |
| Migration Files | Generated Queries | Give the schema to sqlc | `sqlc.yaml` `schema` path |
| Generated Queries | Store | Provides typed queries | Go method calls |
| Store | PostgreSQL | Runs `TransferTx` in one transaction | SQL over TCP, lib/pq |
| Store Tests | Store | Calls `TransferTx` | Go calls |
| Store Tests | PostgreSQL | Opens the test database | SQL over TCP, lib/pq |
| migrate CLI | PostgreSQL | Applies up and down files | SQL over TCP |

Rows for the other containers are not in this page. Level 2 shows their relations to PostgreSQL.

**Evidence:** `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/sqlc/main_test.go`
