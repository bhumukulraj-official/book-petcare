# Progress ledger · PetCare Connect

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`, `SKIPPED`. Test status values: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt file | Stage | Status | Date | Commit | Notes |
|---|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | NOT STARTED | | | |
| `11-plan.md` | Start | NOT STARTED | | | |
| `12-scaffold.md` | Start | NOT STARTED | | | |
| `13-ci-guardrails.md` | Start | NOT STARTED | | | |
| `14-data-model.md` | Start | NOT STARTED | | | |
| `15-auth-permissions.md` | Start | NOT STARTED | | | |
| `16-cross-cutting-foundations.md` | Start | NOT STARTED | | | |
| `20-feature-F1-owners-pets.md` | Build | NOT STARTED | | | |
| `21-feature-F2-appointments.md` | Build | NOT STARTED | | | |
| `22-feature-F3-visits-vaccinations.md` | Build | NOT STARTED | | | |
| `23-feature-F4-due-reminders.md` | Build | NOT STARTED | | | |
| `30-integration-reminder-provider.md` | Build | NOT STARTED | | | |
| `33-files-and-storage.md` | Build | NOT STARTED | | | |
| `35-background-work.md` | Build | NOT STARTED | | | |
| `38-ui-states-and-a11y.md` | Build | NOT STARTED | | | |
| `39-privacy-consent-retention.md` | Build | NOT STARTED | | | |
| `50-unit-test-gap-pass.md` | Test | NOT STARTED | | | |
| `51-integration-tests.md` | Test | NOT STARTED | | | |
| `52-e2e-acceptance.md` | Test | NOT STARTED | | | |
| `53-negative-security-privacy-tests.md` | Test | NOT STARTED | | | |
| `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED | | | |
| `55-test-evidence-register.md` | Test | NOT STARTED | | | |
| `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED | | | |
| `57-performance-smoke.md` | Test | NOT STARTED | | | |
| `60-self-review-and-human-pass.md` | Review | NOT STARTED | | | |
| `61-security-review.md` | Review | NOT STARTED | | | |
| `62-independent-review.md` | Review | NOT STARTED | | | |
| `63-supply-chain-and-license-audit.md` | Review | NOT STARTED | | | |
| `70-deployment-staging.md` | Ship | NOT STARTED | | | |
| `71-backup-restore-runbook.md` | Ship | NOT STARTED | | | |
| `72-handover-docs.md` | Ship | NOT STARTED | | | |
| `73-release-gate-audit.md` | Ship | NOT STARTED | | | |
| `90-bugfix.md` | Utility | NOT STARTED | | | |
| `91-change-request.md` | Utility | NOT STARTED | | | |
| `92-resume-context.md` | Utility | NOT STARTED | | | |
| `93-dependency-update.md` | Utility | NOT STARTED | | | |

Skipped by design (no file): `32-payments` (no payments), `34-llm-features` (no AI model), `36-realtime-or-live-updates` (no realtime need).

## Acceptance cases

| Case ID | Source | Owning prompt | Level | Status | Evidence row |
|---|---|---|---|---|---|
| PC-F1-P | TESTING_STRATEGY | `20` | unit + integration | NOT RUN | |
| PC-F1-F | TESTING_STRATEGY | `20` | unit + integration | NOT RUN | |
| PC-F2-P | TESTING_STRATEGY | `21` | integration | NOT RUN | |
| PC-F2-F | TESTING_STRATEGY | `21` | unit + integration | NOT RUN | |
| PC-F3-P | TESTING_STRATEGY | `22` | integration | NOT RUN | |
| PC-F3-F | TESTING_STRATEGY | `22` | unit + integration | NOT RUN | |
| PC-F4-P | TESTING_STRATEGY | `23` logic, `35` full path | integration | NOT RUN | |
| PC-F4-F | TESTING_STRATEGY | `23` | unit + integration | NOT RUN | |
| PC-S-01 | derived: state transitions | `21`, `22`, `23`, `50` | unit | NOT RUN | |
| PC-S-02 | derived: concurrent bookings | `21` | integration | NOT RUN | |
| PC-S-03 | derived: slot release after commit | `21` | integration | NOT RUN | |
| PC-S-04 | derived: clinical window, addendum, visibility, direct ID | `22` | integration | NOT RUN | |
| PC-S-05 | derived: replay of evaluation, send, callbacks | `23`, `30`, `35` | integration | NOT RUN | |
| PC-X-01 | derived: server-side permissions | `15` | integration | NOT RUN | |
| PC-X-02 | derived: no unnecessary personal data; consent and retention | `39` | integration | NOT RUN | |
| PC-X-03 | derived: staging smoke, restore, representative records | `70`, `71` | staging / ops | NOT RUN | |

E2E journeys in `52`: J1 = PC-F1-P, PC-F2-P, PC-F3-P · J2 = PC-F4-P · J3 = PC-F2-F, PC-F4-F, PC-F1-F, PC-F3-F visible failure paths.

## Open decisions

| ID | Status | Approved assumption (date, approver) |
|---|---|---|
| PC-01 | OPEN | |
| PC-02 | OPEN | |
| PC-03 | OPEN | |
| PC-04 | OPEN | |
| PC-05 | OPEN | |
| PC-06 | OPEN | |
| PC-07 | OPEN | |
| PC-08 | OPEN | |
| GAP-1 | OPEN | |
| GAP-2 | OPEN | |
| GAP-3 | OPEN | |
| GAP-4 | OPEN | |

## Decisions and deviations

(empty — add one line per approved deviation with a link to its ADR)
