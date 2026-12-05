# 10. Quality requirements

The quality goals come from section 1. The tree and scenarios below are inferred from the learning notes and the code (inferred). The repository does not state them as requirements.

## Quality tree

```mermaid
flowchart TD
    Q["Quality of the learning repository"]
    Q --> C["Correctness"]
    Q --> M["Maintainability"]
    Q --> L["Learnability"]
    Q --> S["Security"]
    C --> C1["Atomic transfers"]
    C --> C2["Correct balances under concurrency"]
    M --> M1["Type-safe queries"]
    M --> M2["Repeatable local setup"]
    L --> L1["Notes for each exercise"]
    S --> S1["No credentials in source"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Status |
|----|---------|----------|---------|--------|
| QS-01 | Atomicity | A transfer fails at a later step, after earlier steps have run | No transfer row or entry remains, and balances are unchanged | Not tested. No test covers the failure path. |
| QS-02 | Concurrency | Five transfers of 10 run at the same time between two accounts | All five succeed, and the two balances change by exactly 50 in total | Partly tested. `2) Backend/Go_Transaction/db/sqlc/store_test.go` checks the transfer fields, not the balances. |
| QS-03 | Balance rule | A transfer is larger than the sender balance | The transfer is rejected | Not implemented. The code has no such check. |
| QS-04 | Repeatable setup | A developer runs the postgres, createdb and migrateup targets on a new machine | The database exists and the migrations are applied | Not tested. Needs Docker and the migrate CLI. |
| QS-05 | Credential hygiene | A reader searches the repository for passwords | No real credentials appear in source or config | Not met. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), risk R1. |
