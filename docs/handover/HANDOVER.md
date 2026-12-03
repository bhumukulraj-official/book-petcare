# Handover — PetCare Connect

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for owner/pet roster, appointments, clinical timeline and due reminders |
| Live/staging application and worker | Not deployed | HTTPS URL, vet/reception/owner access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Reminder provider and credentials | Not configured | Client-owned sender/template, sandbox/live evidence and rotated secrets |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named clinic owner/lead vet signatory and approval date |

## Product-specific artifacts to verify

- Owner/pet roster with duplicate rules, required fields and retention; vet/reception/owner permissions.
- Transactional vet slots/capacity, booking/cancellation/reschedule/no-show and time-zone evidence.
- Vet-entered visit/vaccination timeline with clinical-edit rights, edit window/addendum/version and owner visibility.
- Vaccination due rules, reminder lead/approval/schedule and provider delivery/failure status; retry evidence shows no duplicate message.
- Permission evidence: owners see only their own pets; staff/vet/worker cannot exceed clinical or configuration rights.

## Open integration/compliance gates

- PC-01: vet, reception and owner permissions, provisioning and owner access — Client clinic owner — **Open — blocker**.
- PC-02: vet slots/capacity, booking/cancel/reschedule/no-show rules and time zone — Client clinic owner — **Open — blocker**.
- PC-03: owner/pet duplicate rules, required fields and record retention — Client clinic owner — **Open — blocker**.
- PC-04: clinical-edit rights, edit window/addendum/version and owner visibility — Client lead vet — **Open — blocker**.
- PC-05: vaccination types/due rules, reminder lead time, approval and schedule — Client lead vet — **Open — blocker**.
- PC-06: reminder channel/provider, template, consent/opt-out and sender — Client owner + provider — **Open — blocker**.
- PC-07: representative pets/appointments/vaccinations, acceptance signatory and retention — Client owner — **Open — blocker**.
- PC-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, scheduling/clinical/reminder rule versions, synthetic fixtures, timeline/reminder samples and known limitations. Invite the client to its own hosting and reminder provider rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies roster, scheduling, clinical timeline, reminders and restore. Confirm owner/pet/appointment/vaccination/reminder export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider sandbox/live mode, pet/appointment/vaccination/reminder IDs, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed PetCare Connect pilot for one clinic**. Do not call it built, AI-diagnosis-enabled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed owner/pet/clinical data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm roles/scheduling/clinical edit/vaccination/reminder rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
