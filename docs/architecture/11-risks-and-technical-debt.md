# 11. Risks and technical debt

Each risk below comes from code or config that was read. Credential values are not copied here.

| ID | Risk | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| R1 | Database credentials are committed in source, Makefiles and compose files. The repository is public. | Connection strings with user and password in `2) Backend/Database Connection D&P/main.go`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/db/sqlc/main_test.go`, `2) Backend/Unit Testing random data/files/main_test.go`, `2) Backend/Unit Testing random data/files/Makefile`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/db/db.go`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/makefile` and `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md`. Password settings in `2) Backend/Database Connection D&P/docker-compose.yml`, `2) Backend/Go_Transaction/docker-compose.yml` and `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/docker-compose.yml`. | Read the connection string from an environment variable such as `DB_URL`. Keep only placeholder values in an example file. Add the real local env file to `.gitignore`, which lists only `node_modules` today. If the same password is used anywhere else, change it. |
| R2 | Transfers have no balance check. A sender can go negative. | `2) Backend/Go_Transaction/db/sqlc/store.go` subtracts the amount without a check. The migration has no balance rule. The roadmap notes list an insufficient-balance test as a goal. | Check the balance inside the same transaction, after locking the sender row. Or add a `CHECK` on balance. Add a test. |
| R3 | The concurrency test checks too little. | `2) Backend/Go_Transaction/db/sqlc/store_test.go` checks transfer fields only. It does not read the balances after the run. | After the goroutines finish, read both accounts and assert their balances. |
| R4 | The unit testing folder cannot build as laid out (inferred from static reading). | `2) Backend/Unit Testing random data/files/` has no module file. `random.go` declares package `util` and `models.go` declares package `db` in the same folder. Tests import a `util` package under the module name SQL, which the repository does not contain. The Makefile test targets point at a db/sqlc folder that is not in this folder. | Move the util code into its own package folder with its own module file. Align the Makefile paths. |
| R5 | Migration numbering is mixed. | `2) Backend/Go_Transaction/db/migration/001_init.sql` is empty. It sits next to `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`. A migration tool may order these files unexpectedly (inferred). | Remove the empty file, or rename it to match one numbering scheme. |
| R6 | The database image tag is not pinned. | `2) Backend/Database Connection D&P/docker-compose.yml` uses `postgres:latest`. Other files use `postgres:15`. | Pin one version in every file. |
| R7 | Some errors are ignored or hidden. | `rows.Scan` result is not checked in `2) Backend/Database Connection D&P/main.go`. `GetAllUsers` in `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go` does not check `rows.Err()`. `GetPhoneByUserID` in `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/phone.go` replaces every error with "phone not found". | Check each error. Return the real error. Check `rows.Err()` after the loop. |
| R8 | A direct dependency is marked as indirect. | `2) Backend/Redis/redis_go_test/go.mod` lists go-redis with the indirect marker, but `2) Backend/Redis/redis_go_test/main.go` imports it directly. | Tidy the module file with the Go toolchain on a local machine. Remove the marker. |
| R9 | Test coverage has gaps. | No automated tests exist for the connection program, the Redis demo, the 1) SQL exercise or the migration exercise. Account CRUD has helpers only in `2) Backend/Go_Transaction/db/sqlc/account_test.go`. | Add tests for each exercise, starting with the transaction rollback path. |
| R10 | Connection setup is copied across exercises. | Several folders open the database with their own constant and `sql.Open`. | Accept the copies, since ADR-0006 keeps exercises independent. If shared code is wanted, add a small shared module that reads the environment. |
| R11 | Docs have drifted. | The root `README.md` ends with an unfilled database schema section that asks for a DBML file. Root `ARCHITECTURE.md` and `CLAUDE.md` exist outside `docs/` and contain TODO items. | Link the root files from `docs/README.md`, or fold their content into this set. Keep one source for each fact. |

## Gaps against the roadmap

The README lists these goals. The code does not contain them:

- An HTTP REST API with tests and graceful shutdown.
- A concurrent worker pool with job processing.
- A DB-backed API with integration tests.
- A capstone API with authentication, CI and Docker.
- A GitHub Actions workflow to enforce tests.

These are listed in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md) under Gaps.
