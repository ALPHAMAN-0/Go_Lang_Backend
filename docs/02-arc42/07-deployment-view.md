# 7. Deployment view

This section says how the repository runs. Nothing is deployed: everything runs on the developer machine.

## Infrastructure

The repository has no Dockerfile, no CI workflow and no hosting configuration. Everything runs on the developer machine, usually through Docker Compose or a `docker run` command. Diagram: [C4 deployment diagram](../03-c4-model/05-deployment.md).

## Environments

Only one environment is visible: the developer machine. There is no preview or production environment in the repository.

## Build and run

Run the commands from the `2) Backend/Go_Transaction` folder. The Makefile wraps each step. These are the targets as written in `2) Backend/Go_Transaction/Makefile`. They are not run for this documentation.

```text
make postgres     # starts PostgreSQL with docker compose up -d
make createdb     # creates the simple_bank database inside the container
make migrateup    # applies the migration files with the migrate CLI
make sqlc         # regenerates the Go code with sqlc generate
make test         # runs go test -v -cover ./...
```

`make stopdb` stops the container. `make dropdb` drops the database. `make migratedown` rolls back the migrations.

The other exercises run with `go run` in their own folder. Each has its own `go.mod`. The Redis Demo needs a Redis server on `localhost:6379`.

## Compose and container files

| File | Service | Image | Port | Notes |
|------|---------|-------|------|-------|
| `2) Backend/Database Connection D&P/docker-compose.yml` | postgres | `postgres:latest` | 5432 | Image tag is not pinned. Sets the user, password and database name |
| `2) Backend/Go_Transaction/docker-compose.yml` | postgres | `postgres:15` | 5432 | Named volume for data. Sets the user, password and database name |
| `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/docker-compose.yml` | postgres | `postgres:15` | 5432 | Mounts `init.sql` into the container init folder. Sets the user, password and database name |

The values for user and password are not copied here. See [arc42 §11](11-risks-and-technical-debt.md), R1.

The `4) SQLC` exercise has no compose file. Its `makefile` starts a PostgreSQL 15 container with `docker run`.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `DB_URL` (make variable, not an environment variable) | Connection string passed to the migrate CLI by `migrateup` and `migratedown` | Yes, for the migration targets |

The Go code reads no environment variables. Connection strings and the Redis address are constants in the source.

**Evidence:** `2) Backend/Go_Transaction/Makefile`, `2) Backend/Database Connection D&P/docker-compose.yml`, `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/docker-compose.yml`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/makefile`, `2) Backend/Redis/redis_go_test/main.go`
