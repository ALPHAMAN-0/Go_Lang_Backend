# 1. Introduction and goals

## Purpose

This repository is a learning workspace for Go backend topics. The README is a 12-week Go learning roadmap with progress checkboxes. The code sits in exercise folders under `2) Backend/`. Each folder answers one question, such as how to run a transaction or how to generate query code.

## Key features

- Connects to PostgreSQL and runs plain SQL: `2) Backend/Database Connection D&P/main.go`.
- Sets, reads, expires and deletes keys in Redis: `2) Backend/Redis/redis_go_test/main.go`.
- Generates typed Go query code from SQL with sqlc: `2) Backend/Go_Transaction/sqlc.yaml`.
- Moves money between two accounts in one database transaction: `2) Backend/Go_Transaction/db/sqlc/store.go`.
- Applies and rolls back schema migrations through Makefile targets: `2) Backend/Go_Transaction/Makefile`.
- Creates random names, emails and phone numbers for database tests: `2) Backend/Unit Testing random data/files/random.go`.

## Quality goals

The repository states no quality goals. These four goals are inferred from the learning notes and the code (inferred).

| Priority | Goal | Evidence |
|----------|------|----------|
| 1 | Money transfers are all-or-nothing | `2) Backend/Go_Transaction/Learn.md`, `2) Backend/Go_Transaction/db/sqlc/store.go` |
| 2 | Database access is type-safe | `2) Backend/Go_Transaction/sqlc.yaml`, `2) Backend/Generate CRUD Golang Code From SQL/4) SQLC/learn.md` |
| 3 | Local setup is repeatable | `2) Backend/Go_Transaction/docker-compose.yml`, `2) Backend/Go_Transaction/Makefile` |
| 4 | Each topic is easy to learn from | `README.md`, `2) Backend/Go_Transaction/Learn.md` |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository owner (learner) | Runs each exercise, ticks the roadmap and keeps notes |
| Reviewers of pull requests (inferred) | Review code and doc changes |
| Readers of the public repository (inferred) | Read the roadmap and the code examples |
