# 8. Crosscutting concepts

## Persistence

All exercises use database/sql with the lib/pq driver, or sqlc code that wraps it. IDs are `SERIAL` or `BIGSERIAL` columns. The Go_Transaction schema uses `TIMESTAMPTZ` timestamps. The older exercises use `TIMESTAMP`.

## Transactions

`execTx` in `2) Backend/Go_Transaction/db/sqlc/store.go` begins a transaction and runs the callback with queries bound to it. It rolls back on error and commits on success. If the rollback also fails, both errors are reported in one message.

## Validation

Validation happens in the database only. The code does not validate input in Go.

- `NOT NULL` on the main columns.
- `CHECK (amount > 0)` on transfers, in `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`.
- `UNIQUE` on user email, in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/migration/000001_init_schema.up.sql`.
- Foreign keys from transfers and entries to accounts. Phones reference users with `ON DELETE CASCADE`.

No check stops a transfer from leaving a negative balance. Currency is free text.

## Error handling

- Functions return Go errors to their caller. The store and the sqlc methods follow this rule.
- Demo programs use `log.Fatal` on the first error.
- Some errors are dropped. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R7.

## Logging

Output uses `fmt.Println`, `fmt.Printf` and the `log` package. No structured logger is used. The roadmap lists `slog` as a topic, but no code uses it.

## Configuration

Connection strings and the Redis address are constants in the source. The code reads no environment variables. See risk R1.

## Security and authentication

Not applicable: the repository has no authentication or authorisation code. The credential handling is a risk, not a feature. See risk R1.

## Testing

- Tests use the require package from testify.
- `TestMain` opens a real PostgreSQL connection. The tests run against that database, with no mocks (inferred from code).
- Helpers create random data. The random data helpers are in `2) Backend/Unit Testing random data/files/random.go`.

## Concurrency

`TestTransferTx` starts five goroutines. Each runs one transfer and sends the result over a channel. The code has no explicit locks. Row locking would come from the database, and the code does not use `SELECT ... FOR UPDATE` (inferred from code).

## Internationalisation

Not applicable: messages are plain English strings in the code.
