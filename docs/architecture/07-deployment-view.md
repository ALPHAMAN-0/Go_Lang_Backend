# 7. Deployment view

The repository has no Dockerfile, no CI workflow and no hosting configuration. Everything runs on the developer machine.

## Local run

Run the commands from the `2) Backend/Go_Transaction` folder. The Makefile wraps each step.

```text
make postgres     # starts PostgreSQL with docker compose up -d
make createdb     # creates the database inside the container
make migrateup    # applies the migration files with the migrate CLI
make sqlc         # regenerates the Go code with sqlc generate
make test         # runs go test -v -cover over all packages
```

`make stopdb` stops the container. `make migratedown` rolls back the migrations.

## Compose and container files

| File | Service | Image | Port | Notes |
|------|---------|-------|------|-------|
| `2) Backend/Database Connection D&P/docker-compose.yml` | postgres | postgres:latest | 5432 | Image tag is not pinned. Sets user, password and database name. |
| `2) Backend/Go_Transaction/docker-compose.yml` | postgres | postgres:15 | 5432 | Named volume for data. Sets user, password and database name. |
| `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/docker-compose.yml` | postgres | postgres:15 | 5432 | Mounts `init.sql` into the container init folder. Sets user, password and database name. |

The values for user and password are not copied here. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R1.

The 4) SQLC exercise has no compose file. Its Makefile starts a PostgreSQL 15 container with `docker run`.

## Environment variables

The Go code reads no environment variables. The Makefiles use a make variable named `DB_URL`. It is passed to the migrate CLI. The Redis address is a constant.

## Diagram

```mermaid
flowchart LR
    Dev["Developer machine"] -->|"make targets"| Make["Makefile"]
    Make -->|"docker compose or docker run"| PG["PostgreSQL container port 5432"]
    Make -->|"migrate CLI with DB_URL"| PG
    Dev -->|"go test or go run"| GoApp["Exercise module"]
    GoApp -->|"lib pq connection"| PG
    GoApp -->|"localhost port 6379"| RD["Redis server, not defined in repo"]
```
