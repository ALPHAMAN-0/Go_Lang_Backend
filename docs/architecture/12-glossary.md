# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture Decision Record. A short, dated record of one decision. See [../adr/README.md](../adr/README.md). |
| arc42 | A template for architecture documentation, used for this folder. |
| Atomicity | All steps of a transaction succeed, or none of them does. |
| Balance | The amount of money held by an account row. Stored as a whole number (BIGINT). |
| CHECK constraint | A database rule on a column, such as `amount > 0`. |
| Cascade delete | Deleting a user row also deletes its phone rows (`ON DELETE CASCADE`). |
| Docker Compose | A tool that starts the PostgreSQL container from a compose file. |
| Entry | A ledger row for one account. A transfer writes two entries, one negative and one positive. |
| execTx | The helper in the Store that runs a function inside one transaction. |
| Foreign key | A column that must match a row in another table, such as `from_account_id`. |
| go-redis | The Go client library for Redis, version 9 in this repository. |
| golang-migrate | A migration tool that applies numbered up and down SQL files. Its command is `migrate`. |
| Go module | A folder with its own module file that lists its dependencies. Each exercise is one module. |
| lib/pq | The PostgreSQL driver for database/sql. |
| Migration | A versioned SQL change to the schema, with an up and a down file. |
| Mermaid | A text syntax for diagrams. GitHub renders it. |
| Queries | The generated struct that holds the typed query methods. |
| Querier | The generated interface that lists the query methods, used for mocking. |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| sqlc | A tool that generates typed Go code from SQL query files. |
| Store | The Go type in `2) Backend/Go_Transaction/db/sqlc/store.go` that wraps the queries and runs `TransferTx`. |
| TestMain | A Go test hook that runs before the tests. Here it opens the database. |
| testify | A Go testing library. The repository uses its `require` package. |
| Transaction | A group of database statements that run as one unit of work. |
| TTL | Time to live. The Redis demo sets a 10-second expiry on the OTP key. |
| Unique constraint | A database rule that a column value appears only once, such as the user email. |
