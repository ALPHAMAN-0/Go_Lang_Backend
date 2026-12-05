# C4 Level 1: System Context, Go_Lang_Backend

This diagram shows the repository as one box, the learner who works with it, and the external systems and tools it touches. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the exercises and ticks the roadmap"])
    system["<b>Go_Lang_Backend</b><br/>[Software System]<br/>Go exercises for PostgreSQL, Redis, sqlc, transactions and migrations"]
    pg["<b>PostgreSQL</b><br/>[External System]<br/>Stores the exercise tables"]
    redis["<b>Redis Server</b><br/>[External System]<br/>Stores keys with expiry"]
    docker["<b>Docker Compose</b><br/>[External System]<br/>Starts the PostgreSQL container"]
    migrate["<b>migrate CLI</b><br/>[External System]<br/>Applies and rolls back migration files"]
    sqlc["<b>sqlc CLI</b><br/>[External System]<br/>Generates Go code from SQL files"]

    learner -->|"Runs programs and make targets using<br/>[go run, make, go test]"| system
    system -->|"Reads and writes rows using<br/>[SQL over TCP, lib/pq]"| pg
    system -->|"Sets, gets and deletes keys using<br/>[RESP over TCP, port 6379]"| redis
    docker -->|"Starts the container using<br/>[docker compose]"| pg
    migrate -->|"Applies up and down files using<br/>[SQL over TCP, DB_URL]"| pg
    sqlc -->|"Writes Go query code using<br/>[sqlc generate]"| system

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class system c4system
    class pg,redis,docker,migrate,sqlc c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Runs the exercises, reads the code and ticks the roadmap in `README.md` |
| Go_Lang_Backend | Software system | Go 1.26.2 modules | Shows Go database, cache and transaction topics as small programs |
| PostgreSQL | External system | PostgreSQL 15 or latest, in Docker | Stores the tables that the programs create and use |
| Redis Server | External system | Redis, not defined in the repository | Stores the keys that the Redis demo sets and reads |
| Docker Compose | External system | Docker Compose | Starts the PostgreSQL container from the compose files |
| migrate CLI | External system | golang-migrate `migrate` command | Applies the migration files to PostgreSQL |
| sqlc CLI | External system | sqlc v1.31.1 | Reads SQL files and writes the generated Go code |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Go_Lang_Backend | Runs programs and make targets | `go run`, `make`, `go test` |
| Go_Lang_Backend | PostgreSQL | Reads and writes rows | SQL over TCP, lib/pq (`2) Backend/Database Connection D&P/main.go`) |
| Go_Lang_Backend | Redis Server | Sets, gets and deletes keys | RESP over TCP, port 6379 (`2) Backend/Redis/redis_go_test/main.go`) |
| Docker Compose | PostgreSQL | Starts the container | `docker compose up -d` (`2) Backend/Go_Transaction/Makefile`) |
| migrate CLI | PostgreSQL | Applies up and down files | SQL over TCP, `DB_URL` (`2) Backend/Go_Transaction/Makefile`) |
| sqlc CLI | Go_Lang_Backend | Writes Go query code | `sqlc generate` (`2) Backend/Go_Transaction/sqlc.yaml`) |

**Evidence:** `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Database Connection D&P/main.go`, `2) Backend/Redis/redis_go_test/main.go`, `README.md`
