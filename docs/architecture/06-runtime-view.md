# 6. Runtime view

Four scenarios matter most. Each follows the code as it is written.

## Scenario 1: transfer between two accounts

`Store.TransferTx` in `2) Backend/Go_Transaction/db/sqlc/store.go` calls `execTx`. The helper opens one transaction and runs five steps inside it. If any step fails, it rolls back. Otherwise it commits.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Store as "Store TransferTx"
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

The sender balance can go negative. The code does not check it. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R2.

## Scenario 2: Redis demo

`2) Backend/Redis/redis_go_test/main.go` runs five steps in order and exits on the first error.

```mermaid
sequenceDiagram
    participant App as "Redis demo program"
    participant R as "Redis server"
    App->>R: PING
    R-->>App: PONG
    App->>R: SET name
    App->>R: GET name
    App->>R: SET otp with 10 second expiry
    App->>R: GET otp
    App->>R: DEL name
```

## Scenario 3: plain SQL connection

`2) Backend/Database Connection D&P/main.go` opens a connection, pings it, creates a `users` table if it is missing, inserts one row and prints all rows.

```mermaid
sequenceDiagram
    participant App as "Connection program"
    participant DB as "PostgreSQL"
    App->>DB: Open with connection string constant
    App->>DB: Ping
    App->>DB: CREATE TABLE IF NOT EXISTS users
    App->>DB: INSERT one row
    App->>DB: SELECT all rows and print them
```

## Scenario 4: test run

`make test` in `2) Backend/Go_Transaction/Makefile` runs the Go test command over all packages. Before the tests run, `TestMain` opens the database and checks the connection. The tests then call the store directly. There are no mocks in the code.

Not applicable for an HTTP request flow: no HTTP server exists in the repository.
