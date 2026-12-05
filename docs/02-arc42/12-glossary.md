# 12. Glossary

This section defines the terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record: a short, dated record of one decision. See the [ADR index](../04-adr/README.md) |
| arc42 | A template for architecture documentation. This folder follows it |
| Atomicity | All steps of a transaction succeed, or none of them does |
| Balance | The amount of money held by an account row. Stored as a whole number (`BIGINT`) |
| C4 model | A set of diagrams at different zoom levels. See the [C4 pages](../03-c4-model/README.md) |
| CHECK constraint | A database rule on a column, such as `amount > 0` |
| Cascade delete | Deleting a user row also deletes its phone rows (`ON DELETE CASCADE`) |
| Docker Compose | A tool that starts the PostgreSQL container from a compose file |
| Entry | A ledger row for one account. A transfer writes two entries, one negative and one positive |
| execTx | The helper in the Store that runs a function inside one transaction |
| Foreign key | A column that must match a row in another table, such as `from_account_id` |
| go-redis | The Go client library for Redis, version 9 in this repository |
| golang-migrate | A migration tool that applies numbered up and down SQL files. Its command is `migrate` |
| Go module | A folder with its own module file that lists its dependencies. Each exercise is one module |
| lib/pq | The PostgreSQL driver for `database/sql` |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4) |
| Migration | A versioned SQL change to the schema, with an up and a down file |
| Mermaid | A text syntax for diagrams. GitHub renders it |
| Querier | The generated interface that lists the query methods, in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/sqlc/querier.go` |
| Queries | The generated struct that holds the typed query methods |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md) |
| sqlc | A tool that generates typed Go code from SQL query files |
| Store | The Go type in `2) Backend/Go_Transaction/db/sqlc/store.go` that wraps the queries and runs `TransferTx` |
| TestMain | A Go test hook that runs before the tests. Here it opens the database |
| testify | A Go testing library. The repository uses its `require` package |
| Transaction | A group of database statements that run as one unit of work |
| TTL | Time to live. The Redis demo sets a 10-second expiry on the OTP key |
| Unique constraint | A database rule that a column value appears only once, such as the user email |

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Redis/redis_go_test/main.go`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/sqlc/querier.go`
