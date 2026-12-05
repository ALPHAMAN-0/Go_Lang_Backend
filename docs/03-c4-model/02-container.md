# C4 Level 2: Container, Go_Lang_Backend

This diagram opens the system box. It shows the five runnable parts of the repository, the PostgreSQL container they share, and the external services around them. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the exercises"])
    redisSrv["<b>Redis Server</b><br/>[External System]<br/>Stores keys with expiry"]
    dockerC["<b>Docker Compose</b><br/>[External System]<br/>Starts the database container"]
    migrateC["<b>migrate CLI</b><br/>[External System]<br/>Applies migration files"]
    sqlcC["<b>sqlc CLI</b><br/>[External System]<br/>Generates query code"]
    subgraph boundary ["Go_Lang_Backend [Software System]"]
        connDemo["<b>Connection Demo</b><br/>[Container: Go program, database/sql]<br/>Connects, creates a table, inserts and lists rows"]
        redisDemo["<b>Redis Demo</b><br/>[Container: Go program, go-redis v9]<br/>Sets, gets, expires and deletes keys"]
        crud["<b>SQL CRUD Exercises</b><br/>[Container: Go programs]<br/>Hand-written and sqlc-based user and phone CRUD"]
        txModule["<b>Transaction Module</b><br/>[Container: Go module, sqlc, database/sql]<br/>Accounts, entries and transfers in one transaction"]
        randomTests["<b>Random Data Tests</b><br/>[Container: Go test files]<br/>Random users and phones for database tests"]
        pg[("<b>PostgreSQL</b><br/>[Container: PostgreSQL 15 or latest]<br/>Users, phones, accounts, entries and transfers")]
    end

    learner -->|"Runs with go run<br/>[CLI]"| connDemo
    learner -->|"Runs make targets and go test<br/>[make, go]"| txModule
    connDemo -->|"Creates a table and reads and writes rows<br/>[SQL/TCP, lib/pq]"| pg
    crud -->|"Reads and writes users and phones<br/>[SQL/TCP, lib/pq]"| pg
    txModule -->|"Reads and writes accounts and transfers<br/>[SQL/TCP, lib/pq]"| pg
    randomTests -->|"Inserts and reads test rows<br/>[SQL/TCP, lib/pq]"| pg
    redisDemo -->|"Sets, gets and deletes keys<br/>[RESP/TCP, port 6379]"| redisSrv
    dockerC -->|"Starts the container<br/>[docker compose]"| pg
    migrateC -->|"Applies up and down files<br/>[SQL/TCP, DB_URL]"| pg
    sqlcC -->|"Generates Go code from query files<br/>[sqlc generate]"| txModule

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class connDemo,redisDemo,crud,txModule,randomTests,pg c4container
    class redisSrv,dockerC,migrateC,sqlcC c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Connection Demo | Container | Go, `database/sql`, lib/pq | Opens and pings a connection, creates a `users` table, inserts one row and prints all rows |
| Redis Demo | Container | Go, go-redis v9 | Runs five Redis steps in order: ping, set, get with expiry, delete |
| SQL CRUD Exercises | Container | Go, `database/sql`, sqlc | Compares hand-written CRUD (`1) SQL`) with sqlc-generated CRUD (`4) SQLC`) for users and phones |
| Transaction Module | Container | Go, sqlc, testify | Holds the accounts, entries and transfers schema, the generated queries, `TransferTx` and its tests |
| Random Data Tests | Container | Go test files | Creates random names, emails and phone numbers for database tests. Does not build as laid out (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R4) |
| PostgreSQL | Container (data store) | PostgreSQL 15 or latest | Stores the tables of every exercise |
| Redis Server | External system | Redis | Stores the demo keys. Not defined in this repository |
| Docker Compose | External system | Docker Compose | Starts the PostgreSQL container |
| migrate CLI | External system | golang-migrate | Applies up and down SQL files |
| sqlc CLI | External system | sqlc v1.31.1 | Generates typed Go code from SQL |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Connection Demo | Runs the program | `go run` |
| Learner | Transaction Module | Runs make targets and tests | `make`, `go test -v -cover ./...` |
| Connection Demo | PostgreSQL | Creates a table, inserts and lists rows | SQL over TCP, lib/pq |
| SQL CRUD Exercises | PostgreSQL | Reads and writes users and phones | SQL over TCP, lib/pq |
| Transaction Module | PostgreSQL | Reads and writes accounts, entries and transfers | SQL over TCP, lib/pq |
| Random Data Tests | PostgreSQL | Inserts and reads test rows | SQL over TCP, lib/pq |
| Redis Demo | Redis Server | Sets, gets and deletes keys | RESP over TCP, port 6379 |
| Docker Compose | PostgreSQL | Starts the container | Docker |
| migrate CLI | PostgreSQL | Applies up and down files | SQL over TCP, `DB_URL` |
| sqlc CLI | Transaction Module | Generates query code | `sqlc generate` |

**Evidence:** `2) Backend/Database Connection D&P/main.go`, `2) Backend/Redis/redis_go_test/main.go`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/sqlc/user.sql.go`, `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Unit Testing random data/files/user_test.go`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`
