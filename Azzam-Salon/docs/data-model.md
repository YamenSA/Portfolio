# Simplified Data Model

[← Back to the case study](../README.md)

A reduced view of the core business entities. Audit fields, token tables and a few supporting tables are omitted.

```mermaid
erDiagram
    CUSTOMER ||--o{ APPOINTMENT : "books (registered or online guest)"
    TEAM_MEMBER ||--o{ APPOINTMENT : "performs"
    SERVICE ||--o{ APPOINTMENT : "primary service"
    TEAM_MEMBER }o--o{ SERVICE : "offers"
    TEAM_MEMBER ||--o{ WORKING_DAY_SCHEDULE : "has weekly plan"
    WORKING_DAY_SCHEDULE ||--o{ WORKING_INTERVAL : "contains"
    TEAM_MEMBER ||--o{ WORKING_EXCEPTION : "absence"
    TEAM_MEMBER ||--o{ DAY_OVERRIDE : "day off / extra hours"
    SALON_HOURS ||--|| WEEKDAY : "one row per weekday"
    SALON_CLOSURE }o--|| WEEKDAY : "closes specific dates"

    CUSTOMER {
        uuid id
        string name
        string email
        datetime anonymized_at
    }
    APPOINTMENT {
        uuid id
        datetime starts_at
        datetime ends_at
        enum status
        json service_selection
        enum origin
    }
    SERVICE {
        uuid id
        string name
        int duration_minutes
        int price_cents
        bool is_active
    }
    TEAM_MEMBER {
        uuid id
        string name
        bool is_active
    }
```

## Notes

- An appointment belongs to **either** a customer record **or** a named walk-in guest (enforced by a database check constraint). Online bookings without an account create a customer record without a password.
- `service_selection` stores a snapshot (name, duration, price) of every service in a combined booking; `service_id` references the first service.
- Appointment status is one of `confirmed`, `completed`, `cancelled`, `no_show`. The no-overlap rule applies to `confirmed` appointments only.
- Timestamps are stored as UTC; salon hours and working times are interpreted as Europe/Berlin wall-clock time (see [Engineering Challenges](engineering-challenges.md#3-time-zone-management)).
- `WEEKDAY` in the diagram is a modelling aid, not a table.
