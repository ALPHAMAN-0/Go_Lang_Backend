# 3. Context and scope

This section says who works with the repository, which systems it talks to, and what is inside and outside its scope.

## Business context

The repository supports the learning goals in `README.md`. It has no end users, customers or business processes.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Commands (`go run`, `make`, `go test`) and code edits | Program output, test results, the roadmap checklist |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| PostgreSQL | SQL statements and result rows | TCP, port 5432, through `database/sql` and the lib/pq driver |
| Redis | RESP commands: PING, SET, GET, DEL | TCP, `localhost:6379`, through go-redis v9 |
| migrate CLI (golang-migrate) | Up and down SQL files | Reads `db/migration/`, connects with the `DB_URL` make variable |
| sqlc CLI | SQL query and schema files in, Go code out | Local files, `sqlc generate` |
| Docker Compose | Container start and stop | Local Docker engine |

The PostgreSQL address and the Redis address are constants in the source code. The code reads no environment variables. The `DB_URL` value is a make variable, passed to the migrate CLI.

**Diagram:** [C4 Level 1: System Context](../03-c4-model/01-system-context.md)

## Scope

In scope: the exercise programs, their SQL files, their Makefiles and compose files, the test files, and the roadmap.

Out of scope: a deployed service, a web front end, an HTTP server, authentication, and CI. None of these exist in the repository.

**Evidence:** `README.md`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Database Connection D&P/main.go`, `2) Backend/Redis/redis_go_test/main.go`
