# Testing and acceptance — PetCare Connect

Status: **cases defined; execution not yet recorded**. Use synthetic owners/pets, clinic users and reminder provider test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| PC-F1-P / PC-F1-F | Owners/pets | **Pass:** reception creates a valid owner and pet with the approved relationship and sees them in the clinic roster. | **Fail:** invalid contact/date or duplicate leaves the roster unchanged; owner/anonymous cannot read others or edit roster records; cross-clinic access is denied. |
| PC-F2-P / PC-F2-F | Appointments | **Pass:** reception books a valid vet slot and cancels/reschedules/no-shows under PC-02 with history. | **Fail:** overlapping/unavailable slot or stale version leaves the prior appointment unchanged; owner cannot book another's pet or edit staff fields; worker/anonymous cannot book/cancel. |
| PC-F3-P / PC-F3-F | Visits/vaccinations | **Pass:** a vet creates a visit/vaccination with author/version and the owner sees the published own-pet timeline. | **Fail:** invalid dates or stale version leaves the clinical record unchanged; reception/owner cannot create/edit; addendum/edit-window rules hold; no AI diagnosis/treatment appears; cross-owner access is denied. |
| PC-F4-P / PC-F4-F | Due reminders | **Pass:** an eligible vaccination enters the vet-approved schedule, staff queues it and the consented owner receives the approved reminder with provider status. | **Fail:** no consent/opt-out, invalid recipient or provider failure leaves failed/retryable state and no false success; worker cannot approve its rule/queue or alter clinical dates; duplicate schedule/send creates no duplicate message. |

## Scheduling, clinical and provider checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including cancel/reschedule/no-show, addenda and reminder independence.
- Run concurrent bookings for the same vet/resource and confirm no double booking; verify cancelled slots release only after commit.
- Test clinical edit windows/addenda, owner visibility and cross-clinic/owner direct ID access.
- Replay due evaluation/send requests and provider callbacks; confirm one logical reminder and correct opt-out suppression.

## Security and operational checks

- Reception, vet, owner and worker permissions are enforced server-side; owner sees only own pets/timeline; anonymous is denied.
- Clinical records, contacts, logs and reminders exclude unnecessary personal/provider data; retention and consent are verified.
- Staging smoke, backup restore and one representative owner/pet/appointment/visit/vaccination/reminder verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-owner access, clinical-integrity, scheduling or duplicate-message defect is accepted. The clinic owner/lead vet approves F1–F4, slots/clinical/reminder rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Appointment/clinical evidence | Slot/transition, clinical version/addendum and owner visibility |
| Reminder evidence | Due rule, consent/approval, idempotency and provider status |
| Handover | Accepted limitations, retention owner and client signatory |
