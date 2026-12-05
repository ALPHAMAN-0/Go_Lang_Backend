# 3. Context and scope

## Business context

The repository supports the learning goals in `README.md`. It has no end users, customers or business processes.

## Technical context

| Partner | Direction | What is exchanged |
|---------|-----------|-------------------|
| Learner (developer) | In | Runs `go test` and Makefile targets, edits the code |
| PostgreSQL server | Both ways | SQL statements and result rows, through database/sql and the lib/pq driver |
| Redis server | Both ways | PING, SET, GET and DEL commands, through go-redis v9 |
| golang-migrate (`migrate` CLI) | In | Applies and rolls back the up and down migration files |
| sqlc (CLI) | In | Reads SQL query and schema files and writes Go code |
| Docker (Compose) | In | Starts the PostgreSQL containers |

```mermaid
flowchart LR
    Dev["Learner"] -->|"runs make and go test"| Repo["Go exercise modules"]
    Repo -->|"SQL over lib pq"| PG["PostgreSQL"]
    Repo -->|"PING SET GET DEL"| RD["Redis"]
    Mig["migrate CLI"] -->|"up and down files"| PG
    Sqlc["sqlc CLI"] -->|"reads SQL and writes Go"| Repo
    Dock["Docker Compose"] -->|"runs containers"| PG
```

## Scope

In scope: the exercise programs, their SQL files, their Makefiles and compose files, and the roadmap.

Out of scope: a deployed service, a web front end, authentication, and CI. None of these exist in the repository.
