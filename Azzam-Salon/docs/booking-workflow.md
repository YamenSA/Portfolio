# Booking Workflow

[← Back to the case study](../README.md)

A booking happens in five steps in the UI: **services → team member → date and time → contact details → confirmation**. The browser never decides whether a slot is valid; the backend recomputes availability and re-validates the requested slot on submit.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant UI as Next.js booking flow
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Mail as Email provider

    C->>UI: Select one or more services
    C->>UI: Choose a team member (or "first available")
    UI->>API: GET availability (date, services, member)
    API->>DB: Load hours, closures, schedules,<br/>exceptions, existing appointments
    API-->>UI: Free start times for the whole combined duration
    C->>UI: Pick a slot, enter contact details,<br/>accept privacy notice
    UI->>API: POST appointment (selection, slot, contact)
    API->>API: Validate input, recompute offered slots,<br/>compare totals shown to the customer
    alt slot not offered / price or duration changed
        API-->>UI: 409 conflict (nothing is written)
    else slot valid
        API->>DB: Insert appointment (service snapshot,<br/>cancellation token)
        alt database rejects an overlap
            DB-->>API: constraint violation
            API-->>UI: 409 BOOKING_CONFLICT
        else stored
            DB-->>API: committed
            API-->>UI: 201 confirmation
            API-)Mail: Confirmation email (background task)
        end
    end
    UI-->>C: Confirmation view with calendar (.ics) download
```

## What the server checks

1. **Selection:** one to twenty distinct, active services; the displayed total price and duration must still match the server's current values.
2. **Availability:** the exact start and end must be among the slots the availability engine currently offers for the requested member (or any qualified member).
3. **Overlap:** an application-level overlap query runs first for a clear error message; the database constraint is the final guarantee.
4. **Snapshot:** service names, durations and prices are stored with the appointment, so later price-list changes do not alter existing bookings.
5. **Cancellation:** every online booking receives a random cancellation token used for the link in the confirmation email.

## After booking

- Customers with an account can cancel or reschedule from their account; reschedules re-run the same availability and constraint checks.
- Admins see the same appointments in a calendar and can create walk-in appointments or move existing ones.
