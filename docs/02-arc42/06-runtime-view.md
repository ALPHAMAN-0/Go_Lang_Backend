# 6. Runtime view

This section follows four scenarios that matter most. Each one follows the code as it is written. Participant names match the C4 pages.

## Transfer between two accounts

`Store.TransferTx` in `2) Backend/Go_Transaction/db/sqlc/store.go` calls `execTx`. The helper opens one transaction and runs five steps inside it. If any step fails, it rolls back. Otherwise it commits.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Store as "Store"
    participant DB as "PostgreSQL"
    Caller->>Store: TransferTx with from, to and amount
    Store->>DB: BEGIN
    Store->>DB: INSERT into transfers
    Store->>DB: INSERT entry for sender with negative amount
    Store->>DB: INSERT entry for receiver with positive amount
    Store->>DB: UPDATE sender balance by minus amount
    Store->>DB: UPDATE receiver balance by plus amount
    alt a step failed
        Store->>DB: ROLLBACK
        Store-->>Caller: error
    else all steps passed
        Store->>DB: COMMIT
        Store-->>Caller: TransferTxResult
    end
```

Notable points:

- The `amount` column has `CHECK (amount > 0)` in `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`.
- The sender balance can go negative. The code does not check it. See [arc42 §11](11-risks-and-technical-debt.md), R2.
- The rollback path has no automated test (see [RTM NFR-01](../05-rtm/README.md#non-functional-requirements)).

## Redis demo

`2) Backend/Redis/redis_go_test/main.go` runs five steps in order and exits on the first error.

```mermaid
sequenceDiagram
    participant App as "Redis Demo"
    participant R as "Redis Server"
    App->>R: PING
    R-->>App: PONG
    App->>R: SET name
    App->>R: GET name
    App->>R: SET otp with 10 second expiry
    App->>R: GET otp
    App->>R: DEL name
```

## Plain SQL connection

`2) Backend/Database Connection D&P/main.go` opens a connection, pings it, creates a `users` table if it is missing, inserts one row and prints all rows. It stops on the first error, except that the `rows.Scan` result is not checked (see [arc42 §11](11-risks-and-technical-debt.md), R7).

```mermaid
sequenceDiagram
    participant App as "Connection Demo"
    participant DB as "PostgreSQL"
    App->>DB: Open with connection string constant
    App->>DB: Ping
    App->>DB: CREATE TABLE IF NOT EXISTS users
    App->>DB: INSERT one row
    App->>DB: SELECT all rows and print them
```

## Test run

`make test` in `2) Backend/Go_Transaction/Makefile` runs `go test -v -cover ./...` over all packages. Before the tests run, `TestMain` in `2) Backend/Go_Transaction/db/sqlc/main_test.go` opens the database and checks the connection. The tests then call the Store directly. There are no mocks in the code.

```mermaid
sequenceDiagram
    participant Make as "Makefile"
    participant Tests as "Store Tests"
    participant Store as "Store"
    participant DB as "PostgreSQL"
    Make->>Tests: go test -v -cover ./...
    Tests->>DB: TestMain opens the database
    Tests->>Store: TestTransferTx calls TransferTx five times
    Store->>DB: Transfer steps in one transaction
    Store-->>Tests: results and errors
```

Not applicable for an HTTP request flow: no HTTP server exists in the repository.

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/sqlc/main_test.go`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Redis/redis_go_test/main.go`, `2) Backend/Database Connection D&P/main.go`
