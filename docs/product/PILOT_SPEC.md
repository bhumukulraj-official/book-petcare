# Pilot specification — PetCare Connect

Status: **Proposed for client confirmation**. Price: **₹29,500**. Buyer: one clinic within a pet-clinic group. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Pet owners lose paper records and clinics chase vaccination due dates manually. The buyer is the owner/manager of one pet clinic; the buyer pays the studio **₹29,500** and pays reminder-provider, hosting and message fees directly. Today reception keeps owner/pet details and appointments in a register, vets write visit notes on paper and staff call owners about vaccinations. The job is to manage one clinic's pets/owners, book/cancel vet appointments, keep vet-entered visit summaries/vaccination dates and send opt-in due reminders. The buyer can show a pet health timeline and a controlled reminder queue without AI diagnosis or chain tenancy. Success means F1–F4 pass, double booking is prevented, clinical edits are vet-only/audited and reminders are approved/consented/idempotent.

Current cost baseline to confirm before M1: active pets/appointments per month, reception/reminder minutes, reminder channel spend and current register/software cost. No numeric no-show, vaccination-compliance or staff-time improvement is claimed.

### Constraints and assumptions

One clinic, one vet/reception role set, one appointment calendar, one reminder channel/template and one production environment. No clinic-chain tenancy, pharmacy stock, telemedicine, AI diagnosis or automatic treatment recommendations. The client supplies vet/reception/owner permissions, slot/cancel/no-show rules, reminder rules/approval/channel, clinical-edit rights and time zone.

## 2. FRD-level behavior

### Roles and permissions

- **Reception/admin:** manages owners/pets and appointments, views vaccination due list and queues approved reminders; cannot create/edit clinical notes or approve reminder medical rules.
- **Vet:** enters/edits own visit summaries and vaccination dates under the clinical-edit policy, approves reminder rules and views assigned clinic records.
- **Owner:** views own pets, appointments and vet-published visit/vaccination timeline and manages reminder opt-in; cannot edit clinical records or other owners' pets.
- **Worker/service:** evaluates due dates and sends approved reminders; cannot create clinical records, approve its own rules or change appointments.
- **Anonymous/public:** no access to owners, pets, appointments, clinical records or reminders.

### F1 — Manage pets and owner contacts for one clinic

- **Actor:** Reception/admin; owner may view own.
- **Input:** owner name/contact/consent, pet name/species/breed/sex/date of birth or age note and optional identifiers.
- **Output:** `Owner` and `Pet` records scoped to the clinic with an owner-pet relationship.
- **Validation:** required owner/pet fields, bounded contact/notes, valid dates and approved duplicate owner/pet rule.
- **Empty state:** no pets shows an empty roster and an add-owner/pet action.
- **Error state:** invalid contact/date or duplicate leaves the prior roster unchanged and shows field errors.
- **Permission failure:** vet-only clinical rights do not grant owner/pet admin unless assigned; owner/anonymous cannot read other owners or edit roster records.

### F2 — Book and cancel vet appointments

- **Actor:** Reception/admin books/cancels; owner may view own appointments and request/cancel under PC-02.
- **Input:** pet, vet/resource, slot, reason, appointment action and cancellation/no-show reason.
- **Output:** `Appointment` in `requested/booked`, `cancelled`, `completed` or `no_show` with history.
- **Validation:** slot is within approved vet hours/capacity, pet/owner belong to the clinic and no overlapping active appointment exists for the same vet/resource.
- **Empty state:** no appointments shows an empty calendar/list and a book action for authorized staff.
- **Error state:** unavailable/conflicting slot or stale version leaves the prior appointment unchanged and shows a refresh/retry message.
- **Permission failure:** owner cannot book another owner's pet or edit staff fields; worker/anonymous cannot book/cancel; cross-clinic access is denied.

### F3 — Keep vet-entered visits and vaccination dates

- **Actor:** Vet creates/edits; owner reads published own-pet timeline.
- **Input:** pet, visit date, summary, vaccination type/date/next-due date and optional attachment metadata.
- **Output:** `Visit` and `Vaccination` on the pet timeline with author, version and edit history.
- **Validation:** required clinical fields, valid dates, vet permission and approved edit window/addendum rule; no AI diagnosis or treatment recommendation.
- **Empty state:** no visits/vaccinations shows a true empty timeline and a vet add action.
- **Error state:** invalid dates/fields or stale version leaves the prior clinical record unchanged and shows a retryable error.
- **Permission failure:** reception/owner cannot create/edit clinical records; vet cannot edit outside the approved policy; cross-clinic/owner access is denied.

### F4 — Send opt-in due-date reminders

- **Actor:** Worker evaluates; vet approves rule; reception queues; worker sends.
- **Input:** vaccination next-due date, approved lead time/schedule, owner consent/opt-out, approved channel/template and idempotency key.
- **Output:** `Reminder` in `queued`, `approved`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** only due/eligible vaccinations, valid consent/template/recipient and one reminder per pet/vaccination/schedule rule.
- **Empty state:** no eligible/consented due dates shows a true empty queue and no send.
- **Error state:** provider timeout/denial/invalid recipient leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot approve its own rule/queue or alter clinical dates; owner/public cannot send; opted-out contacts are suppressed.

### State and action rules

Appointment: `requested/booked → completed_or_cancelled_or_no_show`; vaccination: `recorded → due → reminded`

- Booking creates `requested/booked` after a transactional slot/capacity check; cancellation moves to `cancelled` with actor/reason; completion/no-show is recorded by authorized staff.
- Rescheduling is a cancel + new booking under PC-02 and preserves both records; a cancelled slot becomes available only after the transaction commits.
- Vet creates a vaccination with next-due date: `recorded`; the approved due window moves `recorded → due`; an approved/sent reminder moves `due → reminded` with reminder state separate from clinical state.
- Clinical edits after the approved window use an addendum/new version under PC-04; prior entries remain auditable and are not silently overwritten.
- Reminder eligibility uses the approved time zone and vet rule. Duplicate due evaluation/send requests are idempotent and cannot create duplicate reminders.
- Provider delivery status updates the reminder only; it never changes vaccination or appointment state.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| PC-01 | Vet, reception and owner permissions, provisioning and owner access | Client clinic owner | **Open — blocker** | M1; blocks F1/F2/F3 |
| PC-02 | Vet slots/capacity, booking/cancel/reschedule/no-show rules and time zone | Client clinic owner | **Open — blocker** | M1; blocks F2 |
| PC-03 | Owner/pet duplicate rules, required fields and record retention | Client clinic owner | **Open — blocker** | M1; blocks F1 |
| PC-04 | Clinical-edit rights, edit window/addendum/version and owner visibility | Client lead vet | **Open — blocker** | M1; blocks F3 |
| PC-05 | Vaccination types/due rules, reminder lead time, approval and schedule | Client lead vet | **Open — blocker** | M1; blocks F4 |
| PC-06 | Reminder channel/provider, template, consent/opt-out and sender | Client owner + provider | **Open — blocker** | M1; blocks F4 |
| PC-07 | Representative pets/appointments/vaccinations, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| PC-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved roles, slots, clinical-edit, reminder and acceptance-owner items must be closed before a development prompt is treated as build-ready.
