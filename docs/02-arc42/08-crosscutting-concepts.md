# 8. Crosscutting concepts

This section covers the concepts that appear across several exercises: persistence, transactions, validation, errors, logging, configuration and testing.

## Domain model

The core tables are Account, Transfer and Entry. Their fields and relations are in [C4 Level 4](../03-c4-model/04-code.md).

## Persistence

All exercises use `database/sql` with the lib/pq driver, or sqlc code that wraps it. IDs are `SERIAL` or `BIGSERIAL` columns. The Transaction Module schema uses `TIMESTAMPTZ` timestamps. The older exercises use `TIMESTAMP`.

## Transactions

`execTx` in `2) Backend/Go_Transaction/db/sqlc/store.go` begins a transaction and runs the callback with queries bound to it. It rolls back on error and commits on success. If the rollback also fails, both errors are reported in one message. See [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md).

## Validation

Validation happens in the database only. The Go code does not validate input.

- `NOT NULL` on the main columns.
- `CHECK (amount > 0)` on transfers, in `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`.
- `UNIQUE` on user email, in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/migration/000001_init_schema.up.sql`.
- Foreign keys from transfers and entries to accounts. Phones reference users with `ON DELETE CASCADE` in the same `4) SQLC` migration.

No check stops a transfer from leaving a negative balance. Currency is free text.

## Error handling

- Functions return Go errors to their caller. The Store and the sqlc methods follow this rule.
- Demo programs use `log.Fatal` on the first error.
- Some errors are dropped or replaced. See [arc42 §11](11-risks-and-technical-debt.md), R7.

## Logging

Output uses `fmt.Println`, `fmt.Printf` and the `log` package. No structured logger is used. The roadmap lists `slog` as a topic, but no code uses it.

## Configuration

Connection strings and the Redis address are constants in the source. The code reads no environment variables. The migrate targets take `DB_URL` as a make variable. See [arc42 §11](11-risks-and-technical-debt.md), R1.

## Security and authentication

Not applicable: the repository has no authentication or authorisation code. The credential handling is a risk, not a feature. See [arc42 §11](11-risks-and-technical-debt.md), R1.

## Testing

- Tests use the `require` package from testify.
- `TestMain` opens a real PostgreSQL connection. The tests run against that database, with no mocks (inferred from code).
- Helpers create random data. The random data helpers are in `2) Backend/Unit Testing random data/files/random.go`, and the Transaction Module has its own helpers in `2) Backend/Go_Transaction/db/sqlc/account_test.go`.
- Test coverage is partial. See [RTM coverage summary](../05-rtm/README.md#coverage-summary).

## Concurrency

`TestTransferTx` starts five goroutines. Each runs one transfer and sends the result over a channel. The code has no explicit locks. The code does not use `SELECT ... FOR UPDATE` (inferred from code).

## Internationalisation

Not applicable: messages are plain English strings in the code.

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/migration/000001_init_schema.up.sql`, `2) Backend/Unit Testing random data/files/random.go`, `2) Backend/Database Connection D&P/main.go`
