# C4 model

The C4 model shows the architecture as maps at different zoom levels: the system in its context, its containers, the components inside one container, the code, and where things run. The diagrams here are the single source for the structure; arc42 links to them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The repository as one box, its learner and the tools and services it touches | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable programs, the Transaction Module and the PostgreSQL container | Technical readers |
| 3 | [03-component.md](03-component.md) | The parts inside the Transaction Module | Developers |
| 4 | [04-code.md](04-code.md) | The three core tables of the transaction schema | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run on a developer machine | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]<br/>this repository"]
    c["<b>Container</b><br/>[Container: Go]"]
    k["<b>Component</b><br/>[Component: Go]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container: PostgreSQL]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. **Every arrow** points one way and has a label: a verb phrase plus the protocol or technology.
3. **Every diagram** has a heading that names its level and scope.
4. **At most about 15 to 20 elements** per diagram. Larger areas are split.
5. **Same names everywhere**: in the C4 pages, in arc42, in the ADRs and in the RTM.
6. **Only what exists.** Each element and arrow is backed by code or config. Platform behaviour that the code does not call directly is not drawn.

## Names used in every page

| Name | Kind | What it is |
|------|------|------------|
| Learner | Person | The repository owner who runs the exercises |
| Go_Lang_Backend | Software system | This repository: a set of Go learning exercises |
| Connection Demo | Container | Go program in `2) Backend/Database Connection D&P/` |
| Redis Demo | Container | Go program in `2) Backend/Redis/redis_go_test/` |
| SQL CRUD Exercises | Container | Go programs in `2) Backend/Generate CRUD Golang Code From SQL/` (folders `1) SQL` and `4) SQLC`) |
| Transaction Module | Container | Go module in `2) Backend/Go_Transaction/` (sqlc, store, tests) |
| Random Data Tests | Container | Test files in `2) Backend/Unit Testing random data/files/` (no module file) |
| PostgreSQL | Container (data store) | PostgreSQL server started by Docker Compose |
| Redis Server | External system | Redis at `localhost:6379`; not started by this repository |
| Docker Compose | External system | Starts the PostgreSQL container from the compose files |
| migrate CLI | External system | golang-migrate command `migrate`, run by the Makefiles |
| sqlc CLI | External system | Code generator `sqlc generate`, run by the Makefile |
| Query Files | Component | `2) Backend/Go_Transaction/db/query/*.sql` |
| Migration Files | Component | `2) Backend/Go_Transaction/db/migration/*.sql` |
| Generated Queries | Component | `2) Backend/Go_Transaction/db/sqlc/*.sql.go`, `models.go`, `db.go` |
| Store | Component | `2) Backend/Go_Transaction/db/sqlc/store.go` (`TransferTx`, `execTx`) |
| Store Tests | Component | `2) Backend/Go_Transaction/db/sqlc/*_test.go` |
| Makefile | Component | `2) Backend/Go_Transaction/Makefile` (make targets) |
