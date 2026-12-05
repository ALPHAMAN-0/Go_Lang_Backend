# arc42 architecture documentation

This folder follows the arc42 template for architecture documentation (arc42.org). Each of the 12 sections is one file.

Go_Lang_Backend is a set of separate Go exercise modules under `2) Backend/`. Each exercise is a small program or a test suite. The main runtime pieces are PostgreSQL (through database/sql with the lib/pq driver), a Redis client demo, sqlc-generated query code and golang-migrate SQL migration files. The repository deploys nothing. All services run on the developer machine, usually through Docker Compose.

## Sections

| No. | Section | File |
|-----|---------|------|
| 1 | Introduction and goals | [01-introduction-and-goals.md](01-introduction-and-goals.md) |
| 2 | Architecture constraints | [02-architecture-constraints.md](02-architecture-constraints.md) |
| 3 | Context and scope | [03-context-and-scope.md](03-context-and-scope.md) |
| 4 | Solution strategy | [04-solution-strategy.md](04-solution-strategy.md) |
| 5 | Building block view | [05-building-block-view.md](05-building-block-view.md) |
| 6 | Runtime view | [06-runtime-view.md](06-runtime-view.md) |
| 7 | Deployment view | [07-deployment-view.md](07-deployment-view.md) |
| 8 | Crosscutting concepts | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) |
| 9 | Architecture decisions | [09-architecture-decisions.md](09-architecture-decisions.md) |
| 10 | Quality requirements | [10-quality-requirements.md](10-quality-requirements.md) |
| 11 | Risks and technical debt | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) |
| 12 | Glossary | [12-glossary.md](12-glossary.md) |

The ADRs are in [../adr/README.md](../adr/README.md). The requirements traceability matrix is in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
