# Deployment, integrations and operations — PetCare Connect

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, reminder provider, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded reminder worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private reminder/log storage if used.
- One approved reminder channel/provider with sender/template and sandbox/live access (PC-06). Client clinic owner/lead vet supplies vet/reception/owner permissions (PC-01), slots/capacity/booking/cancel/reschedule/no-show/time zone (PC-02), owner/pet duplicate/required/retention rules (PC-03), clinical-edit rights/edit window/addendum/version/owner visibility (PC-04), vaccination types/due rules/reminder lead/approval/schedule (PC-05), reminder template/consent/opt-out (PC-06), representative fixtures and acceptance signatory.
- The client pays reminder-provider, hosting and message fees directly. No AI diagnosis, telemedicine, pharmacy or chain-tenancy account is required.

## Provider-specific readiness

Close PC-01 to PC-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` in sandbox/test mode: approved sender/template/consent, delivery status and failure retry. Test transactional vet scheduling and clinical version/addendum behavior. A reminder failure must remain visible, and no clinical/vaccination success may be fabricated.

## Environment separation

Use separate synthetic development, staging and production clinics, databases, reminder senders and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and vet/reception/owner sessions.
- `CLINIC_TIME_ZONE`, `VET_SLOT_RULES`, `BOOKING_CANCEL_RULE`, `NO_SHOW_RULE` — scheduling behavior.
- `OWNER_PET_DUPLICATE_RULE`, `PET_REQUIRED_FIELDS`, `RECORD_RETENTION_DAYS` — roster/retention.
- `CLINICAL_EDIT_WINDOW`, `CLINICAL_ADDENDUM_RULE`, `OWNER_VISIBILITY_RULE` — clinical version/access.
- `VACCINATION_DUE_RULES`, `REMINDER_LEAD_TIMES`, `REMINDER_APPROVAL_REQUIRED=true`, `REMINDER_SCHEDULE` — due/reminder behavior.
- `REMINDER_PROVIDER`, `REMINDER_API_BASE_URL`, `REMINDER_API_KEY`, `REMINDER_SENDER`, `REMINDER_TEMPLATE_ID`, `REMINDER_WEBHOOK_SECRET`, `REMINDER_MAX_ATTEMPTS` — approved reminder path.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit owner/pet clinical data, reminder tokens, credentials or session secrets. Use synthetic pets/owners until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed reminder worker with `npm run worker`. Configure the reminder sandbox webhook with signature verification where supported. Run F1–F4 smoke and failure cases: duplicate owner/pet, slot conflict/cancel/no-show, unauthorized clinical edit and missing consent/failed reminder.
4. Verify owner/pet roster, transactional vet slots, visit/vaccination timeline/version/addendum, due evaluation/approval and provider reminder status. Replay reminder jobs and confirm no duplicate message; confirm owners see only their own pets and approved clinical fields.
5. Deploy production only after client approval. Record version, migration, scheduling/clinical/reminder versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client clinic owner/technical contact owns database backups, reminder account recovery and owner/pet/clinical retention. Proposed baseline until PC-07 closes: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Owner/pet/appointment/vaccination/reminder retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe scheduling conflicts, clinical edit/version errors, reminder failures/old jobs, due-rule errors, database health and backup age. Alert through one client-approved channel without owner/pet clinical payloads or secrets. Track reminder/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Reminder provider outage/expired credential:** pause sends, preserve queued reminders, rotate/re-authorize and replay idempotently; verify no duplicate messages.
- **Incorrect clinical/vaccination record:** pause affected edits/reminders, preserve version/addendum evidence, obtain lead-vet correction and identify affected pets/owners; never silently overwrite clinical history.
- **Owner/pet data exposure:** revoke affected sessions/provider tokens, stop public sharing, preserve sanitized evidence and notify the clinic owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
