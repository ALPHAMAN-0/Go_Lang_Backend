# Requirements Traceability Matrix

The repository has no formal requirements list. The requirements below come from `README.md` and `go_learning_roadmap.json` (the learning goals), from the learning notes such as `2) Backend/Go_Transaction/Learn.md` (what each exercise should teach), and from behaviour that the code clearly shows (marked "Inferred from code"). They were traced on 2026-12-06 against commit `536e6bc`.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Open a PostgreSQL connection and confirm it with a ping | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-use-postgresql-as-relational-database.md) | `2) Backend/Database Connection D&P/main.go` | None (no automated test) | Implemented |
| FR-02 | Create a table, insert a row and read rows with plain SQL | Inferred from code | [§6 Plain SQL connection](../02-arc42/06-runtime-view.md#plain-sql-connection) | `2) Backend/Database Connection D&P/main.go` | None (no automated test) | Implemented |
| FR-03 | Set, get, expire and delete keys in Redis | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6 Redis demo](../02-arc42/06-runtime-view.md#redis-demo) | `2) Backend/Redis/redis_go_test/main.go` | None (no automated test) | Implemented |
| FR-04 | Generate typed Go query code from SQL files with sqlc | `2) Backend/Go_Transaction/Learn.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-use-sqlc-for-data-access-code.md) | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/sqlc/account.sql.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (indirect) | Implemented |
| FR-05 | Create accounts, record a transfer and write one entry for each account | `2) Backend/Go_Transaction/Learn.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/query/entry.sql`, `2) Backend/Go_Transaction/db/query/transfer.sql` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` | Implemented |
| FR-06 | Move an amount between two accounts in one database transaction, and roll back when any step fails | `2) Backend/Go_Transaction/Learn.md` | [§6 Transfer](../02-arc42/06-runtime-view.md#transfer-between-two-accounts), [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (success path only; rollback not tested) | Implemented |
| FR-07 | Reject a transfer when the sender has insufficient balance | `2) Backend/Go_Transaction/Learn.md` (step 9 names this test) | [§11](../02-arc42/11-risks-and-technical-debt.md) R2, [§10 QS-03](../02-arc42/10-quality-requirements.md#quality-scenarios) | None. `2) Backend/Go_Transaction/db/sqlc/store.go` has no balance check | None (no automated test) | Not implemented |
| FR-08 | Reject transfer amounts that are zero or negative | Inferred from code | [§8 Validation](../02-arc42/08-crosscutting-concepts.md#validation) | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql` | None (no automated test) | Implemented |
| FR-09 | Store users with a unique email, and link phones to users with cascade delete | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8 Validation](../02-arc42/08-crosscutting-concepts.md#validation) | `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/db/migration/000001_init_schema.up.sql` | `2) Backend/Unit Testing random data/files/user_test.go`, `2) Backend/Unit Testing random data/files/phone_test.go` (not buildable as laid out, see [§11](../02-arc42/11-risks-and-technical-debt.md) R4) | Partial |
| FR-10 | Start, create, drop, migrate and test the local database with Makefile targets | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-use-golang-migrate-for-schema-changes.md) | `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/docker-compose.yml` | None (no automated test) | Implemented |
| FR-11 | Track progress on a 12-week Go roadmap with checkboxes | `README.md` | [§1](../02-arc42/01-introduction-and-goals.md) | `README.md`, `go_learning_roadmap.json` | None (no automated test) | Implemented |
| FR-12 | Keep balances correct when transfers run at the same time | `2) Backend/Go_Transaction/Learn.md` (step 8) | [§10 QS-02](../02-arc42/10-quality-requirements.md#quality-scenarios), [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md) | `2) Backend/Go_Transaction/db/sqlc/store.go` | `2) Backend/Go_Transaction/db/sqlc/store_test.go` (checks transfer fields, not balances) | Partial |
| FR-13 | Create random names, emails and phone numbers for database tests | Inferred from code | [§8 Testing](../02-arc42/08-crosscutting-concepts.md#testing) | `2) Backend/Unit Testing random data/files/random.go` | `2) Backend/Unit Testing random data/files/user_test.go`, `2) Backend/Unit Testing random data/files/phone_test.go` (not buildable as laid out, see [§11](../02-arc42/11-risks-and-technical-debt.md) R4) | Partial |
| FR-14 | Read back, list and delete accounts, entries and transfers through generated query methods | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `2) Backend/Go_Transaction/db/sqlc/account.sql.go`, `2) Backend/Go_Transaction/db/sqlc/entry.sql.go`, `2) Backend/Go_Transaction/db/sqlc/transfer.sql.go` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Writes for one transfer are atomic: all steps apply, or none does | Inferred from code | [§8 Transactions](../02-arc42/08-crosscutting-concepts.md#transactions), [ADR-0004](../04-adr/0004-run-transfers-in-a-database-transaction.md), [§10 QS-01](../02-arc42/10-quality-requirements.md#quality-scenarios) | `2) Backend/Go_Transaction/db/sqlc/store.go` | None (rollback path has no automated test) | Implemented |
| NFR-02 | Queries are checked against the schema when the Go code is generated | `2) Backend/Go_Transaction/Learn.md`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md` | [ADR-0003](../04-adr/0003-use-sqlc-for-data-access-code.md) | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/sqlc/models.go` | None (no automated test). `sqlc generate` was not run for this review | Unverified |
| NFR-03 | The local database setup is repeatable with Docker and Makefile targets | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-use-postgresql-as-relational-database.md) | `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Go_Transaction/Makefile` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 17 (14 FR, 3 NFR) |
| With an automated test | 6 (FR-04 indirect; FR-09 and FR-13 point at files that do not build as laid out) |
| Implemented / Partial / Not implemented / Unverified / Removed | 12 / 3 / 1 / 1 / 0 |

## Gaps

- **No automated test:** FR-01, FR-02, FR-03, FR-07, FR-08, FR-10, FR-11, FR-14, NFR-01 (rollback path), NFR-02, NFR-03. FR-07 cannot be tested because it is not implemented. FR-08, FR-10 and FR-11 are checked by reading only. NFR-02 and NFR-03 have no check that runs against the generated code or the Docker setup.
- **Stated but not implemented:** FR-07 (insufficient-balance rejection). `2) Backend/Go_Transaction/Learn.md` names this test.
- **Partial:** FR-09 (its test files do not build as laid out), FR-12 (the test does not read balances), FR-13 (its test files do not build as laid out).
- **Unverified:** NFR-02. Reading the code cannot tell whether the generated code matches the SQL, because `sqlc generate` was not run.
- **Documented features missing from the code:** duplicate-request handling and deadlock handling (`2) Backend/Go_Transaction/Learn.md`, step 9, names both as things to test). An HTTP REST API with tests and graceful shutdown, a concurrent worker pool, a DB-backed API with integration tests, a capstone API with authentication, CI and Docker, and a GitHub Actions workflow are all listed in `README.md` and are not checked off. No code covers them.
- **Account CRUD test coverage:** the generated account methods in `2) Backend/Go_Transaction/db/sqlc/account.sql.go` have no test of their own. `2) Backend/Go_Transaction/db/sqlc/account_test.go` contains helper functions only.
