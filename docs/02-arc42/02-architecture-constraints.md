# 2. Architecture constraints

This section lists the limits the repository works within: versions, tools, the lack of organisational rules, and the coding conventions visible in the files.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Go 1.26.2 | `go 1.26.2` in `2) Backend/Go_Transaction/go.mod` and `2) Backend/Redis/redis_go_test/go.mod` |
| One Go module per exercise, none at the root | Module files sit in the exercise folders. The repository root and the random data folder have none (see [ADR-0006](../04-adr/0006-keep-each-exercise-an-independent-go-module.md)) |
| PostgreSQL driver is lib/pq v1.12.3 | `2) Backend/Go_Transaction/go.mod` |
| Tests use testify v1.11.1 | `2) Backend/Go_Transaction/go.mod` |
| Redis client is go-redis v9.19.0 | `2) Backend/Redis/redis_go_test/go.mod` |
| Generated code comes from sqlc v1.31.1 | Header of `2) Backend/Go_Transaction/db/sqlc/db.go` |
| PostgreSQL runs in Docker | Compose files and Makefile targets, for example `2) Backend/Go_Transaction/docker-compose.yml`. The `4) SQLC` exercise uses `docker run` in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/makefile` |
| Redis is expected at `localhost:6379` with no password | Constant address and empty password in `2) Backend/Redis/redis_go_test/main.go`. The repository does not start Redis |
| Connection strings are hard-coded | See [arc42 §11](11-risks-and-technical-debt.md), risk R1 |
| The `migrate` CLI must be installed | `2) Backend/Write & Run Database Migration/learn.md` (install with Homebrew) and the `migrate` lines in `2) Backend/Go_Transaction/Makefile` |
| The `sqlc` CLI must be installed to run `sqlc generate` | `sqlc` target in `2) Backend/Go_Transaction/Makefile` |
| Docker must be installed | Compose files and the `docker` commands in the Makefiles |

## Organisational constraints

Not applicable: none stated in the repository. The repository has no CI workflow, no `.github` folder and no contribution guide.

## Conventions

- Folder names use spaces, `&` and numeric prefixes, for example `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/`.
- Learning notes are named `learn.md` or `Learn.md`. Both spellings exist.
- Query files use sqlc annotations, for example `-- name: CreateAccount :one`, with `:one`, `:many` or `:exec` (`2) Backend/Go_Transaction/db/query/account.sql`).
- Makefiles use the same target names: `postgres`, `createdb`, `dropdb`, `migrateup`, `migratedown`, `sqlc`, `test` and `stopdb` (`2) Backend/Go_Transaction/Makefile`).
- Migration pairs are named `NNNNNN_name.up.sql` and `NNNNNN_name.down.sql` (`2) Backend/Go_Transaction/db/migration/`).
- The roadmap is tracked by changing `- [ ]` to `- [x]` in `README.md`.

**Evidence:** `2) Backend/Go_Transaction/go.mod`, `2) Backend/Redis/redis_go_test/go.mod`, `2) Backend/Go_Transaction/db/sqlc/db.go`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Redis/redis_go_test/main.go`, `README.md`
