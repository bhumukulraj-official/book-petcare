# Product requirements — PetCare Connect

Status: proposed for client confirmation. Budget envelope: ₹29,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Pet owners lose paper records and clinics chase vaccination due dates manually. The buyer is the owner/manager of one pet clinic; the buyer pays the studio **₹29,500** and pays reminder-provider, hosting and message fees directly. Today reception keeps owner/pet details and appointments in a register, vets write visit notes on paper and staff call owners about vaccinations. The job is to manage one clinic's pets/owners, book/cancel vet appointments, keep vet-entered visit summaries/vaccination dates and send opt-in due reminders. The buyer can show a pet health timeline and a controlled reminder queue without AI diagnosis or chain tenancy.

## Users and intended result

- **Reception/admin:** manages owners/pets and appointments, views due lists and queues approved reminders; cannot create/edit clinical notes.
- **Vet:** enters/edits own visit summaries and vaccination dates under policy, approves reminder rules and views clinic records.
- **Owner:** views own pets, appointments and published timeline and manages reminder opt-in; cannot edit clinical records.
- **Worker/service:** evaluates due dates and sends approved reminders; cannot create clinical records, approve rules or change appointments.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage owners, contact/consent and pets for one clinic with explicit relationships.
2. **F2:** Book, cancel, reschedule and no-show vet appointments with transactional slot/capacity guards.
3. **F3:** Keep vet-entered visit summaries and vaccination dates with version/addendum history and owner-visible timelines.
4. **F4:** Send opt-in, vet-rule-approved, staff-queued due-date reminders with provider status and idempotent retry.

## Main user journey

Reception creates owner/pet records and books a conflict-free vet slot. The vet records the visit and vaccination/next-due date. The owner sees the published timeline. Due evaluation creates a reminder, staff approves/queues it and the provider status is recorded. Clinical edits are versioned; provider callbacks never change clinical or appointment state.

Domain lifecycle proposal: appointment `requested/booked → completed_or_cancelled_or_no_show`; vaccination `recorded → due → reminded`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove concurrent booking cannot double-book, clinical edit/addendum rules hold, owners cannot see others and reminders are consented/idempotent.
- Prove provider failure is visible, opt-out is honored and no provider callback changes clinical/appointment state.
- No clinic-chain tenancy, pharmacy stock, telemedicine, AI diagnosis or automatic treatment recommendation claim. Agree numeric targets using representative pets/appointments before acceptance.

## Dependencies and launch constraints

- The client supplies vet/reception/owner permissions, slot/cancel/no-show rules, reminder rules/approval/channel, clinical-edit rights and time zone (`PILOT_SPEC.md` §3).
- One clinic, one vet/reception role set, one appointment calendar, one reminder channel/template and one production environment.
- No clinic-chain tenancy, pharmacy stock, telemedicine, automatic treatment recommendations or AI diagnosis.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged clinic/owner access, transactional scheduling guards, clinical version history, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable owner/timeline screens. Baseline workload is one clinic, not a chain platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. PC-01 through PC-07 are unresolved build/acceptance blockers; PC-08 is a commercial gate.
