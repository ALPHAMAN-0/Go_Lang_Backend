# arc42 architecture documentation

This folder follows the arc42 template (arc42.org). Each of the 12 sections is one file.

Go_Lang_Backend is a set of separate Go exercise modules under `2) Backend/`. Each exercise is a small program or a test suite. The main runtime pieces are PostgreSQL (through `database/sql` with the lib/pq driver), a Redis client demo, sqlc-generated query code and golang-migrate SQL migration files. The repository deploys nothing. All services run on the developer machine, usually through Docker Compose.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A learning repository with six small Go topics. Quality goals are inferred |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Go 1.26.2, PostgreSQL and Redis through Docker, one module per exercise |
| 3 | [Context and scope](03-context-and-scope.md) | The learner, PostgreSQL, Redis and three tools. No users or business processes |
| 4 | [Solution strategy](04-solution-strategy.md) | PostgreSQL, sqlc, one transaction for transfers, golang-migrate |
| 5 | [Building block view](05-building-block-view.md) | Exercise folders, and the files of the Transaction Module |
| 6 | [Runtime view](06-runtime-view.md) | Transfer, Redis demo, plain SQL connection, and the test run |
| 7 | [Deployment view](07-deployment-view.md) | Docker Compose and Makefile targets on a developer machine |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, transactions, database-only validation, testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Six accepted ADRs, listed with dates |
| 10 | [Quality requirements](10-quality-requirements.md) | Atomic transfers, balance rule, repeatable setup, credential hygiene |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Committed credentials, missing balance check, broken random data folder |
| 12 | [Glossary](12-glossary.md) | Terms of the transaction, migration and Redis exercises |

## Quick tour

For a 10-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md). Then open the [C4 Level 2](../03-c4-model/02-container.md) diagram.

The ADRs are in the [ADR index](../04-adr/README.md). The requirements are in the [RTM](../05-rtm/README.md).
