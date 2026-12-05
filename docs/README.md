# Go_Lang_Backend documentation

This folder documents the Go_Lang_Backend repository. The repository is a collection of Go learning exercises: a 12-week roadmap and small programs for PostgreSQL connections, Redis, sqlc-generated data access, database transactions, schema migrations and tests with random data. It is not one deployed application.

## Index

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, sections 1 to 12 |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs): index and blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code and tests |

Files outside this folder that describe the repository are `README.md` (the learning roadmap), `ARCHITECTURE.md` and `CLAUDE.md`. The last two were already in the repository before this docs set. This set does not change them.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change that alters architecture, requirements or deployment updates the matching doc in the same pull request as the code.
- A new architectural decision gets a new ADR. Accepted ADRs are never rewritten. A later decision supersedes an earlier ADR with a new ADR that says so.
- Every new requirement gets a row in the RTM.
- Anything inferred from code is marked `(inferred)`. A date that the repository does not show is written as `unknown`.

## Status of this set

This set was reconstructed from the code on 2026-12-05. It is a backfill. Where the repository gives no evidence, the docs say so.
