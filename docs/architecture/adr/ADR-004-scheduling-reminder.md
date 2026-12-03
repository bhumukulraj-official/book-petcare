# ADR-004 — Transactional appointments and approved idempotent reminders

- **Status:** Accepted
- **Context:** Concurrent bookings can overlap, clinical dates can change, and reminder sends can repeat or fail after provider acceptance.
- **Decision:** Use a PostgreSQL transaction/locking strategy for vet/resource slot capacity and appointment version guards. Rescheduling is cancel + new booking with history. Evaluate vaccination due dates in the approved time zone, persist a reminder with an idempotency key, require vet-approved rules and staff queue approval, then send through the approved provider/template. Verify delivery callbacks where available and honor opt-out. Provider status never changes clinical/appointment state.
- **Consequences:** Double booking and duplicate reminders are prevented and provider failures remain visible. The client must close slot/clinical/reminder policy. Automated treatment recommendations or provider-initiated clinical changes require new scope and clinical review.
