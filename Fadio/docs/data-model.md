# Data Model & Integrity

Fadio persists all operational data in a local **SQLite** database managed by **Drift** (currently at **Schema v11**, supporting backward-compatible upgrades from **v2**). The schema comprises **19 tables** across shop operations, workforce tracking, commissions, daily closings, and dormant sync metadata.

## 1. Abstracted Entity-Relationship Model

The diagram below shows the core operational entities and their verified relationships (3 internal sync-queue/metadata tables for the disabled sync module are omitted for clarity).

```mermaid
erDiagram
    BRANCH ||--o{ EMPLOYEE : "employs"
    BRANCH ||--o{ SERVICE : "offers"
    BRANCH ||--o{ CLOCK_ENTRY : "tracks shifts"
    BRANCH ||--o{ TRANSACTION : "records"
    BRANCH ||--o{ EXPENSE : "incurs"
    BRANCH ||--o{ EXPENSE_TEMPLATE : "defines"
    BRANCH ||--o{ RECURRING_EXPENSE : "schedules"
    BRANCH ||--o{ REVENUE_CORRECTION : "audits cash"
    BRANCH ||--o{ DAILY_CLOSING : "closes day"

    CATEGORY ||--o{ SERVICE : "groups"
    CATEGORY ||--o{ EXPENSE : "classifies"
    CATEGORY ||--o{ EXPENSE_TEMPLATE : "classifies"
    CATEGORY ||--o{ RECURRING_EXPENSE : "classifies"

    EMPLOYEE ||--o{ CLOCK_ENTRY : "clocks in/out"
    EMPLOYEE ||--o{ TRANSACTION : "performs"
    EMPLOYEE ||--o{ DAILY_CLOSING : "closes"
    EMPLOYEE ||--o{ COMMISSION_ASSIGNMENT : "assigned model"
    EMPLOYEE ||--o| PIN_LOCKOUT : "rate-limited by"

    TRANSACTION ||--|{ TRANSACTION_ITEM : "contains"
    SERVICE ||--o{ TRANSACTION_ITEM : "billed as"

    RECURRING_EXPENSE ||--o{ EXPENSE : "generates"
    REVENUE_CORRECTION ||--o{ DAILY_CLOSING : "linked to"

    COMMISSION_MODEL_VERSION ||--|{ COMMISSION_TIER : "defines tiers"
    COMMISSION_MODEL_VERSION ||--o{ COMMISSION_ASSIGNMENT : "activated via"
```

## 2. Core Data-Integrity Invariants

1. **Integer Cents Only (`int`)**: All monetary amounts, prices, tips, expenses, and cash differences are stored and calculated as integer cents—never floating-point `double`. Inputs are validated against upper bounds (`999,999,999` cents per amount; quantity `<= 9,999`) before multiplication to prevent overflow.
2. **UUID v4 & Enforced Foreign Keys**: Every business entity uses a UUID v4 primary key. SQLite foreign key enforcement (`PRAGMA foreign_keys = ON`) is enabled on every database open alongside a startup orphan-repair check (`ForeignKeyRepair`).
3. **Revenue vs. Tips Separation**: Service revenue (`revenueCents`) strictly excludes tips. Tips are stored separately (`tipCents`) while cash reconciliation (`cashExpectedCents`) accounts for cash revenue plus cash tips.
4. **Immutable Audit History (No Hard Deletes)**:
   - Master data (`employees`, `services`, `categories`, `branches`, `recurring_expenses`) are deactivated via `is_active` flags rather than deleted.
   - Transactions and expenses use `status` (`completed` / `voided`, `active` / `voided`) and `replacement_expense_id` links rather than destructive deletion.
   - Line items and expenses store immutable snapshots (`service_name_snapshot`, `category_name_snapshot`) so historical reports remain accurate even if catalog names change later.
   - Since Schema v9, the first manual edit to a shift preserves `original_clock_in` and `original_clock_out` alongside `manually_corrected_at` and `correction_note`, while subsequent edits never overwrite the original timestamps.
5. **Database-Level Uniqueness Constraints**:
   - Partial unique index ensuring **at most one open shift per employee** across all branches (`WHERE clock_out IS NULL`).
   - Unique employee numbers per branch (`(branch_id, employee_number)`).
   - Partial unique index preventing **duplicate recurring expense generation** per due date (`(recurring_expense_id, recurring_due_date)`).
   - Versioned commission assignment revision indexes per employee and shop default.
6. **Local Timezone & Mixed-Unit Safety**: Instants are persisted in UTC, while business-day boundaries and half-open report ranges (`[start, endExclusive)`) are computed in local shop time via `DateTimeUtils` to handle Daylight Saving Time transitions accurately. Historical timestamp unit differences (Unix seconds on expense/correction tables vs. Unix milliseconds on transactional tables) are explicitly preserved and normalized during legacy `v2–v7` migrations.
