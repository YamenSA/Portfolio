# Engineering Challenges

[← Back to the case study](../README.md)

Three problems that shaped the design of Azzam Salon. Each section follows the same structure: problem, technical approach, trade-offs, outcome. Statements about results refer only to what the repository and its test runs demonstrate.

## 1. Preventing Double Bookings

### Problem
Two customers can pick the same free slot at nearly the same time, and an admin can book a walk-in while an online booking is in flight. A purely application-side "is this slot free?" check is not enough, because both requests can pass the check before either one writes.

### Technical Approach
Protection works in layers:

1. **Server-side availability.** The browser only displays offered slots. On submit, the backend recomputes the offered slots and rejects the request unless the exact start and end are still among them.
2. **Application-level overlap query** for confirmed appointments of the chosen team member. This gives fast, clean error handling in the common case.
3. **Database constraint as the final authority.** A PostgreSQL `EXCLUDE USING GIST` constraint on `(team_member_id, time range)`, limited to rows with status `confirmed`, makes overlapping confirmed appointments for the same team member impossible, regardless of which code path wrote them.
4. **Uniform conflict handling.** An integrity error at commit time is caught, the transaction is rolled back and the API returns the same `409 BOOKING_CONFLICT` as the application-level check.

Cancelled and no-show appointments are excluded from the constraint, so a cancelled slot becomes bookable again without special handling.

### Trade-offs
- The constraint is PostgreSQL-specific. The default test suite runs on in-memory SQLite, where only the application-level check exists; the constraint itself is covered by a separate PostgreSQL test run.
- The application-level pre-check is intentionally redundant. It improves error messages but is not what guarantees correctness.
- Constraint-based protection is per team member. A booking for "any available stylist" is resolved to a concrete member before writing.

### Outcome
In a local PostgreSQL run of the project's `postgres`-marked tests (15 tests), the overlap-rejection test and the combined-booking constraint test passed. No concurrent load or stress test is part of the repository, so behaviour under heavy parallel traffic has not been measured.

## 2. Dynamic Appointment Scheduling

### Problem
Free slots depend on many inputs at once: salon opening hours and closed days, each team member's weekly plan (including split shifts), absences and one-off day overrides, existing appointments, which services each member offers, a minimum lead time and a booking horizon. A customer may also combine several services with different durations into one visit.

### Technical Approach
- Availability is **computed on demand**, not stored. For a date, the engine starts from salon hours and closures, intersects them with the member's working intervals, applies absences and day overrides, subtracts confirmed appointments, and emits start times on a 15-minute grid.
- A combined booking is treated as **one block** whose duration is the sum of the selected services. A start time is only offered if the whole block fits, and only members who offer *all* selected services qualify.
- "First available" merges slots across qualified members and resolves to a concrete member at booking time.
- The selected services are **snapshotted** (name, duration, price) on the appointment. Later price-list edits do not change existing appointments, and moving an appointment preserves its booked duration.

### Trade-offs
- Computing on demand keeps the data model simple and always current, at the cost of recomputation on every availability request. The repository contains a performance test, but no published benchmark.
- A single contiguous block per visit is simpler for customers and staff than interleaving services, but it can offer fewer start times on busy days.
- The 15-minute grid is a product choice that trades flexibility for a tidy calendar.

### Outcome
Unit and integration tests cover hours, closures, exceptions, overrides, combined durations, tail blocking and forged selections. These tests passed in the local run described in the [case study](../README.md#testing--quality-assurance).

## 3. Time Zone Management

### Problem
The salon thinks in local wall-clock time (Europe/Berlin), but daylight saving time makes "09:00" a different UTC instant in summer and winter. Early versions stored salon wall time in timestamp columns as if it were UTC, which looks correct until the clocks change, and breaks reminders ("24 hours before") and the display of appointments across the changeover.

### Technical Approach
- **Storage:** the database stores real UTC instants.
- **Interpretation:** salon hours, working times and appointment times are converted per date with the IANA time zone database (`zoneinfo`), never with a fixed offset.
- **API contract:** naive datetimes arriving from outside are interpreted as Berlin wall time; responses carry the Berlin offset.
- **Frontend:** all formatting goes through one helper using `Intl` with an explicit `Europe/Berlin` zone, and the admin calendar is configured with the same zone, so the result does not depend on the viewer's browser time zone.
- **Migration of existing data:** a dedicated migration converts historic rows from "wall time stored as UTC" to real UTC. It is classified per row, supports dry-run and rollback, aborts on ambiguous rows (for example inside the daylight-saving changeover hour) until an explicit decision is recorded, and re-creates the overlap constraint inside the same migration so that bulk shifts cannot trip it.
- A schema test fails when a new timestamp column is added without being classified for the migration.

### Trade-offs
- Converting per row is slower and more intricate than a uniform shift, but a uniform shift would be wrong for rows on different sides of a DST change.
- Ambiguous rows need a human decision instead of an automatic guess.
- The system is deliberately single-time-zone: it models one salon in one location.

### Outcome
The project's PostgreSQL migration tests (upgrade, idempotency, exact downgrade round-trip, DST edge rows, overlap handling) passed locally, and the frontend time tests passed under several `TZ` settings. Whether the migration behaved as intended on the production dataset is not something the repository can prove.
