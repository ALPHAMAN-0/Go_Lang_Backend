# 1. Introduction and goals

This section says what Go_Lang_Backend is for, which features it shows, and which quality goals matter most.

## Requirements overview

Go_Lang_Backend is a learning repository, not a deployed application. It is a set of small Go programs under `2) Backend/`, each showing one backend topic:

- Connects to PostgreSQL and runs plain SQL (`2) Backend/Database Connection D&P/main.go`). Requirement FR-01 and FR-02.
- Sets, reads, expires and deletes keys in Redis (`2) Backend/Redis/redis_go_test/main.go`). FR-03.
- Generates typed Go query code from SQL with sqlc (`2) Backend/Go_Transaction/sqlc.yaml`). FR-04.
- Moves money between two accounts in one database transaction (`2) Backend/Go_Transaction/db/sqlc/store.go`). FR-05, FR-06.
- Applies and rolls back schema migrations through Makefile targets (`2) Backend/Go_Transaction/Makefile`). FR-10.
- Creates random names, emails and phone numbers for database tests (`2) Backend/Unit Testing random data/files/random.go`). FR-13.

The full list of requirements, with their status and tests, is in the [RTM](../05-rtm/README.md).

## Quality goals

The repository states no quality goals. The goals below are inferred from the learning notes and the code (inferred).

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Reliability (correctness of data) | A transfer must be all-or-nothing (inferred) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Maintainability (type-safe data access) | Queries are checked when code is generated (inferred) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Portability (repeatable local setup) | Each exercise should start on a new machine with Docker and Makefile targets (inferred) | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Learnability (not an ISO characteristic) | The purpose of the repository is to teach each topic (`README.md`, `2) Backend/Go_Transaction/Learn.md`) | None: stated in `README.md` |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner (repository owner) | Runs each exercise, ticks the roadmap in `README.md` and keeps notes |
| Reviewer (inferred) | Reads code and doc changes in the same commit (or pull request) |
| Reader of the public repository | Reads the roadmap and the code examples |

**Evidence:** `README.md`, `2) Backend/Go_Transaction/Learn.md`, `2) Backend/Go_Transaction/Makefile`, `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Database Connection D&P/main.go`, `2) Backend/Redis/redis_go_test/main.go`
