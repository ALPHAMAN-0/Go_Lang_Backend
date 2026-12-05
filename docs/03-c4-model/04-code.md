# C4 Level 4: Code, core domain model of the Transaction Module

This diagram shows the three tables at the centre of the transaction exercise and how they relate. It is for developers. Only the fields that the migration defines are listed.

```mermaid
classDiagram
    class Account {
        +int64 id
        +string owner
        +int64 balance
        +string currency
        +timestamptz created_at
    }
    class Transfer {
        +int64 id
        +int64 from_account_id
        +int64 to_account_id
        +int64 amount
        +timestamptz created_at
    }
    class Entry {
        +int64 id
        +int64 account_id
        +int64 amount
        +timestamptz created_at
    }
    Transfer "many" --> "1" Account : from account
    Transfer "many" --> "1" Account : to account
    Entry "many" --> "1" Account : belongs to
```

## Elements

| Element | Type | Source | Responsibility |
|---------|------|--------|----------------|
| Account | Table (generated struct `Account`) | `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql` | Holds the owner, the balance and the currency of one account |
| Transfer | Table (generated struct `Transfer`) | same file | Records one transfer between two accounts. `amount` must be greater than zero |
| Entry | Table (generated struct `Entry`) | same file | Records one signed amount for one account. A transfer writes two entries |

## Relationships

| From | To | Description | Rule in the schema |
|------|----|-------------|--------------------|
| Transfer | Account | `from_account_id` | Foreign key to `accounts(id)` |
| Transfer | Account | `to_account_id` | Foreign key to `accounts(id)` |
| Entry | Account | `account_id` | Foreign key to `accounts(id)` |

The `balance` column has no check. The sender balance can go negative (see [arc42 §11, risk R2](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `2) Backend/Go_Transaction/db/migration/000001_init_schema.up.sql`, `2) Backend/Go_Transaction/db/query/account.sql`, `2) Backend/Go_Transaction/db/sqlc/store.go`
