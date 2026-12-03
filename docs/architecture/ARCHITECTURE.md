# Architecture — PetCare Connect

Status: proposed minimal design for the ₹29,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded reminder worker.** Modules: clinic identity/roles → owner/pet roster → transactional vet scheduling → vet visit/vaccination timeline/versioning → due evaluation/approval/provider send → owner read-only timeline → audit. Every mutation passes server-side validation and clinic/owner/pet scope authorization. No AI diagnosis, telemedicine, pharmacy or chain-tenancy module exists.

Data flow: owner/pet → appointment slot transaction → vet clinical entry/vaccination due date → due evaluation → approved reminder queue → provider send/status. Clinical edits are versioned/addended. Provider failure leaves retryable state and never false success or clinical changes.

## Conceptual data model and access

- `Owner(id,businessId,name,contactRef,consentStatus)` — Reception read/write; Vet read; Owner read/update own contact/consent; Worker read eligible.
- `Pet(id,businessId,ownerId,name,species,breed,sex,birthDateOrNote,status)` — Reception read/write; Vet read; Owner read own; Worker read.
- `Appointment(id,businessId,petId,vetId,startsAt,endsAt,status,reason,version,cancelledReason)` — Reception read/write; Vet read/update assigned; Owner read own/request-cancel under PC-02; Worker read.
- `Visit(id,petId,vetId,visitDate,summary,version,status)` — Vet read/write under PC-04; Reception read limited if granted; Owner read published own; Worker read.
- `Vaccination(id,petId,visitId,type,administeredAt,nextDueAt,status,version)` — Vet read/write; Reception read due list; Owner read own; Worker read eligibility.
- `ReminderRule(id,businessId,vaccinationType,leadTime,schedule,templateVersion,approvedBy,status)` — Vet read/write/approve; Reception read; Worker read.
- `Reminder(id,vaccinationId,ruleId,idempotencyKey,status,providerReference,sanitizedError,approvedBy,nextAttemptAt)` — Reception read/queue/retry; Vet read; Worker create/update; Owner receives own message only.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Clinic admin/Vet read within scope; service append. Redact contacts/clinical/provider data.

All entities carry stable IDs, business scope and created/updated timestamps. Appointment slots have transaction/version guards. Clinical records are versioned/addended. Unique reminder idempotency key and provider event ID. Exact constraints/retention are implemented after PC-01 to PC-07 close.

## State flow and invariants

Appointment: `requested/booked → completed_or_cancelled_or_no_show`; vaccination: `recorded → due → reminded`

- Booking creates `requested/booked` after a transactional slot/capacity check; cancellation moves to `cancelled` with actor/reason; completion/no-show is recorded by authorized staff.
- Rescheduling is cancel + new booking under PC-02 and preserves both records; a cancelled slot becomes available only after commit.
- Vet creates vaccination with next-due date: `recorded`; approved due window moves `recorded → due`; approved/sent reminder moves `due → reminded` with reminder state separate from clinical state.
- Clinical edits after the approved window use an addendum/new version under PC-04; prior entries remain auditable and are not silently overwritten.
- Reminder eligibility uses the approved time zone and vet rule. Duplicate due evaluation/send requests are idempotent and cannot create duplicate reminders.
- Provider delivery status updates the reminder only; it never changes vaccination or appointment state.

Reject invalid transitions and stale versions. A failed booking/save/send leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-clinic scope. Every owner, pet, appointment, clinical and reminder query checks clinic/role/owner scope; anonymous access is denied.
- Use one maintained auth mechanism with secure sessions. Reception manages roster/appointments; vets own clinical records/rules; owners read own timeline and manage consent; worker cannot create clinical records or approve its own rules.
- Validate slots/capacity, clinical fields/dates, owner/pet relationships, reminder consent/template and idempotency. Parameterize database access.
- Record audit for roster, appointments, clinical versions/addenda, reminder approval/send and denied attempts. Keep clinical/contact data out of logs and unnecessary messages.
- Use synthetic owners/pets/provider test mode until production approval. Agree retention/backup, consent and offboarding before live records.

## Product-specific safety / design decisions

- No AI diagnosis or automatic treatment recommendation; clinical entries are vet-authored.
- Appointment capacity is transactional; double booking is rejected.
- Clinical edits are versioned/addended and owner visibility is controlled.
- Reminders require vet-approved rules, owner opt-in and staff queue approval; provider status never changes clinical state.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
