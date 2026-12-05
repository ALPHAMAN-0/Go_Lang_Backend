# 10. Quality requirements

This section turns the quality goals of [section 1](01-introduction-and-goals.md) into a tree and scenarios. The repository does not state these as requirements; they are inferred from the learning notes and the code (inferred). Each scenario names its NFR and FR where one exists.

## Quality tree

```mermaid
flowchart LR
    Q["Quality of the learning repository"]
    Q --> C["Reliability"]
    Q --> M["Maintainability"]
    Q --> P["Portability"]
    Q --> S["Security"]
    C --> C1["Atomic transfers: QS-01, QS-02"]
    C --> C2["Balance rule: QS-03"]
    M --> M1["Type-safe queries: QS-04"]
    P --> P1["Repeatable local setup: QS-04"]
    S --> S1["No credentials in source: QS-05"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement | Status |
|----|---------|----------|---------|---------------------|--------|
| QS-01 | Atomicity | A transfer fails at a later step, after earlier steps have run | No transfer row or entry remains, and balances are unchanged | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not tested. No test covers the failure path |
| QS-02 | Concurrency | Five transfers of 10 run at the same time between two accounts | All five succeed, and the two balances change by exactly 50 in total | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) | Partly tested. `2) Backend/Go_Transaction/db/sqlc/store_test.go` checks the transfer fields, not the balances |
| QS-03 | Balance rule | A transfer is larger than the sender balance | The transfer is rejected. Target not defined in the repository | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) | Not implemented. The code has no such check |
| QS-04 | Repeatable setup | A developer runs the `postgres`, `createdb` and `migrateup` targets on a new machine | The database exists and the migrations are applied. Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not tested. Needs Docker and the migrate CLI |
| QS-05 | Credential hygiene | A reader searches the repository for passwords | No real credentials appear in source or config. Target not defined | None in the RTM | Not met. See [arc42 §11](11-risks-and-technical-debt.md), R1 |

**Evidence:** `2) Backend/Go_Transaction/db/sqlc/store.go`, `2) Backend/Go_Transaction/db/sqlc/store_test.go`, `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/Makefile`
