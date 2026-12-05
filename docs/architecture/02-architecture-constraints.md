# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Go 1.26.2 | The module files declare `go 1.26.2`, for example `2) Backend/Go_Transaction/go.mod` |
| No Go module at the repository root | Most exercise folders have their own module file. The root has none, and the unit testing folder has none either. |
| PostgreSQL runs in Docker | Compose files and Makefile targets, for example `2) Backend/Go_Transaction/docker-compose.yml` |
| PostgreSQL driver is lib/pq v1.12.3 | `2) Backend/Go_Transaction/go.mod` |
| Generated code comes from sqlc v1.31.1 | Header of `2) Backend/Go_Transaction/db/sqlc/db.go` |
| Redis is expected at localhost port 6379 with no password | Constant in `2) Backend/Redis/redis_go_test/main.go` |
| Connection strings are hard-coded | See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R1 |
| The golang-migrate CLI (`migrate`) must be installed | `2) Backend/Write & Run Database Migration/learn.md` (install with Homebrew) |
| The sqlc CLI must be installed to run `sqlc generate` | Makefile targets in `2) Backend/Go_Transaction/Makefile` |
| Docker must be installed | Compose files and `docker` commands in the Makefiles |

## Organisational constraints

Not applicable: the repository has no CI workflow, contribution guide or team rules. The repository has no `.github` folder.

## Conventions

- Folder names use spaces, `&` and numeric prefixes, for example `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/`.
- Learning notes are named `learn.md` or `Learn.md`. Both spellings exist.
- Query files use sqlc annotations: `-- name: CreateAccount :one`, with `:one`, `:many` or `:exec`.
- Makefiles use the same target names: `postgres`, `createdb`, `dropdb`, `migrateup`, `migratedown`, `sqlc` and `test`.
- The roadmap is tracked by changing `- [ ]` to `- [x]` in `README.md`.
