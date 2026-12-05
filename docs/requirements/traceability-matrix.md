# Requirements traceability matrix

## Sources

The repository has no formal requirements list. The requirements below come from three places:

- `README.md` and `go_learning_roadmap.json`, which state the learning goals.
- The learning notes, such as `2) Backend/Go_Transaction/Learn.md`, which state what the exercise should teach.
- The code itself. Rows marked "Inferred from code" describe behaviour the code shows (inferred).

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | Some of the requirement is in the code, or its tests do not cover all of it. |
| Not implemented | The requirement is described, but the code does not contain it. |
| Unverified | The code cannot be checked by static reading alone. |

"Verification" lists the test files that exercise the requirement. A test that reaches the code only through another layer is marked "indirect".

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Open a PostgreSQL connection and confirm it with a ping. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-postgresql-as-relational-database.md) | `2) Backend/Database Connection D&P/main.go` | None (no automated test) | Implemented |
| FR-02 | Create a table, insert a row and read rows with plain SQL. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `2) Backend/Database Connection D&P/main.go` | None (no automated test) | Implemented |
| FR-03 | Set, get, expire and delete keys in Redis. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `2) Backend/Redis/redis_go_test/main.go` | None (no automated test) | Implemented |
| FR-04 | Generate typed Go query code from SQL files with sqlc. | `2) Backend/Go_Transaction/Learn.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-use-sqlc-for-data-access-code.md) | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/sqlc/account.sql.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (indirect) | Implemented |
| FR-05 | Create accounts, record a transfer and write one entry for each account. | `2) Backend/Go_Transaction/Learn.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/query/entry.sql`, `2) Backend/Go_Transaction/db/query/transfer.sql` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` | Implemented |
| FR-06 | Move an amount between two accounts in one database transaction, and roll back when any step fails. | `2) Backend/Go_Transaction/Learn.md` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (success path only; rollback not tested) | Implemented |
| FR-07 | Reject a transfer when the sender has insufficient balance. | `2) Backend/Go_Transaction/Learn.md` (step 9 names this test) | [§11](../architecture/11-risks-and-technical-debt.md), risk R2 | None. `2) Backend/Go_Transaction/db/sqlc/store.go` has no balance check. | None (no automated test) | Not implemented |
| FR-08 | Reject transfer amounts that are zero or negative. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql` | None (no automated test) | Implemented |
| FR-09 | Store users with a unique email, and link phones to users with cascade delete. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/migration/000001_init_schema.up.sql` | `2) Backend/Unit Testing random data/files/user_test.go`, `2) Backend/Unit Testing random data/files/phone_test.go` (not buildable as laid out, see risk R4) | Partial |
| FR-10 | Start, create, drop, migrate and test the local database with Makefile targets. | Inferred from code | [§7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-use-golang-migrate-for-schema-changes.md) | `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/docker-compose.yml` | None (no automated test) | Implemented |
| FR-11 | Track progress on a 12-week Go roadmap with checkboxes. | `README.md` | [§1](../architecture/01-introduction-and-goals.md) | `README.md`, `go_learning_roadmap.json` | None (no automated test) | Implemented |
| FR-12 | Keep balances correct when transfers run at the same time. | `2) Backend/Go_Transaction/Learn.md` (step 8) | [§10](../architecture/10-quality-requirements.md) QS-02, [ADR-0004](../adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (checks transfer fields, not balances) | Partial |
| FR-13 | Create random names, emails and phone numbers for database tests. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `2) Backend/Unit Testing random data/files/random.go` | `2) Backend/Unit Testing random data/files/user_test.go`, `2) Backend/Unit Testing random data/files/phone_test.go` (not buildable as laid out, see risk R4) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Writes for one transfer are atomic: all steps apply, or none does. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-run-transfers-in-a-database-transaction.md), [§10](../architecture/10-quality-requirements.md) QS-01 | `2) Backend/Go_Transaction/db/sqlc/store.go` | None (rollback path has no automated test) | Implemented |
| NFR-02 | Queries are checked against the schema when the Go code is generated. | `2) Backend/Go_Transaction/Learn.md`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md` | [ADR-0003](../adr/0003-use-sqlc-for-data-access-code.md) | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/sqlc/models.go` | None (no automated test). `sqlc generate` was not run for this review. | Unverified |
| NFR-03 | The local database setup is repeatable with Docker and Makefile targets. | Inferred from code | [§7](../architecture/07-deployment-view.md), [ADR-0002](../adr/0002-use-postgresql-as-relational-database.md) | `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Go_Transaction/Makefile` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 16 in total. 13 functional (FR) and 3 non-functional (NFR).
- With automated tests: 6. These are FR-04, FR-05, FR-06, FR-09, FR-12 and FR-13. FR-04 is indirect. No NFR has an automated test.
- Implemented: 11.
- Partial: 3 (FR-09, FR-12, FR-13).
- Not implemented: 1 (FR-07).
- Unverified: 1 (NFR-02).

## Gaps

### Requirements without automated tests

- FR-01, FR-02 and FR-03: the connection program and the Redis demo have no tests.
- FR-07: not implemented, so it cannot be tested.
- FR-08, FR-10 and FR-11: checked by reading only.
- NFR-01: the rollback path has no test.
- NFR-02 and NFR-03: no check runs against the generated code or the Docker setup.

### Documented features missing from the code

- Insufficient-balance rejection (FR-07). `2) Backend/Go_Transaction/Learn.md` names this test.
- Duplicate-request handling and deadlock handling. `2) Backend/Go_Transaction/Learn.md` (step 9) names both as things to test. No code covers either.
- An HTTP REST API with tests and graceful shutdown. This is a practice project in `README.md`, not checked off.
- A concurrent worker pool with job processing. This is a practice project in `README.md`, not checked off.
- A DB-backed API with integration tests. This is a milestone in `README.md`, not checked off.
- A capstone API with authentication, CI and Docker. This is a practice project in `README.md`, not checked off.
- A GitHub Actions workflow to enforce tests. This is a suggestion in `README.md`. No workflow exists.

### Account CRUD test coverage

- The generated account methods in `2) Backend/Go_Transaction/db/sqlc/account.sql.go` have no test of their own. `2) Backend/Go_Transaction/db/sqlc/account_test.go` contains helper functions only.
