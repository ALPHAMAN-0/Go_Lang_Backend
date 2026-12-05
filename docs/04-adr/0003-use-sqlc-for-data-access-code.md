---
status: accepted
date: 2026-05-02
decision-makers: project maintainers
---

# Use sqlc to generate data access code

## Context and Problem Statement

Go has several ways to reach a database. Hand-written scanning is verbose and fails only at run time. How should the data access code for the transaction exercise be written?

## Decision Drivers

* SQL errors should appear before run time.
* Query results should be typed Go values.
* The repository compares approaches, so the choice must be visible in the code.

## Considered Options

* sqlc: generate typed Go methods from SQL query files
* Hand-written `database/sql` code
* GORM
* sqlx

## Decision Outcome

Chosen option: "sqlc", because its `sqlc.yaml` reads SQL from `db/query/` and the migration folder, and the generated files in `db/sqlc/` give typed methods. The `1) SQL` exercise keeps hand-written `database/sql` code for comparison.

### Consequences

* Good, because SQL errors appear when the code is generated, not at run time.
* Good, because the generated methods are typed.
* Bad, because the generated files must be regenerated with `sqlc generate` after each SQL change (the `sqlc` Makefile target).
* Bad, because generated code is committed, so it can be out of date. No check in the repository catches this (inferred).

### Confirmation

`2) Backend/Go_Transaction/sqlc.yaml` names the query and schema folders. The generated files in `2) Backend/Go_Transaction/db/sqlc/` carry a "DO NOT EDIT" header and name sqlc v1.31.1. Running `sqlc generate` and comparing the output is the manual check. The repository has no automated check.

## Pros and Cons of the Options

### Hand-written `database/sql`

* Good, because there is no code generation step, and each query is explicit. The `1) SQL` exercise uses it.
* Bad, because row scanning is manual and mistakes appear only at run time.

### GORM

* Good, because it has built-in CRUD, migrations, hooks and associations (the learning note lists these).
* Bad, because the SQL it runs is hidden, and it adds overhead, according to the learning note.

### sqlx

* Good, because it maps rows to structs on top of `database/sql`.
* Bad, because SQL errors still appear only at run time (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Go_Transaction/db/sqlc/db.go`, `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Generate CRUD Golang Code From SQL/1) SQL/models/user.go`, `2) Backend/Go_Transaction/Learn.md`. The earliest git evidence is commit `611d579` (2026-05-02). The learning notes in `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md` compare the options. The original reasoning was not recorded; points marked (inferred) are reconstructed. The repository does not use GORM or sqlx.
