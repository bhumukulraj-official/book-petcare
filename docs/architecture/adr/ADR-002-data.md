# ADR-002 — PostgreSQL with clinical versioning and scheduling guards

- **Status:** Accepted
- **Context:** Appointments must not overlap, clinical edits must be attributable, and vaccination reminders must not duplicate.
- **Decision:** Use PostgreSQL for `Owner`, `Pet`, `Appointment`, `Visit`, `Vaccination`, `ReminderRule`, `Reminder`, `ProviderEvent` and `AuditEntry`. Enforce clinic/owner/pet scope, transactional vet/resource slot guards and unique reminder idempotency keys. Store clinical versions/addenda rather than silently overwriting and keep provider event IDs unique.
- **Consequences:** Scheduling and clinical history are reproducible and auditable. The client must approve retention and edit/reminder rules. Exact constraints/indexes are set after PC-01 to PC-06 close.
