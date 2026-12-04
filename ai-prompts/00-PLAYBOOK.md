# 00 — Playbook (for the human) · PetCare Connect

## 1. Product, stack, gates
- **PetCare Connect:** a bounded pilot for one pet clinic. Reception manages owners, pets and vet appointments; vets enter visit summaries and vaccination dates; owners view their own published timeline; opt-in vaccination due reminders go through one approved WhatsApp/SMS provider. Budget ₹29,500 (`docs/product/SCOPE.md`).
- **Stack:** one Next.js full-stack app, PostgreSQL, a bounded worker (`npm run worker`), one reminder provider. Language, ORM, auth library, test runner and worker mechanism are not fixed by the docs (GAP-2).
- **Gates:** **M1** scope feasibility (F1 inputs, samples, permissions, provider sandbox success) · **M2** reviewable pilot (F1–F4 and failure handling on staging) · **M3** handover (acceptance tests, repository/export, deployment instructions, restore evidence, named signatory).

## 2. Run order
Numeric order. **Exception: `16` runs before any `20+` prompt** (it is the foundation features reuse). Each prompt is a separate chat unless noted; one stage per chat for long stages; commit after each green stage. Every prompt creates or updates `_state/PROGRESS.md`.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint for you |
|---|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock` | Plan, read-only | yes | all docs | `_state/SPEC-LOCK.md` | **Run first.** Owner answers questions and approves or rejects each assumption |
| 11 | `11-plan` | Plan | no | docs, SPEC-LOCK | `_state/PLAN.md` | Approve the plan and dependency list before `12` |
| 12 | `12-scaffold` | Agent | no | ADR-001, DEPLOYMENT | skeleton, tooling, README, `.env.example` | Review lockfile and configs (protected) |
| 13 | `13-ci-guardrails` | Agent | no | TESTING_STRATEGY | CI, CODEOWNERS, PR template | Enable branch protection yourself |
| 14 | `14-data-model` | Plan then Agent | no | ARCHITECTURE, ADR-002/004 | schema, migrations, seeds | Read every constraint and migration |
| 15 | `15-auth-permissions` | Plan then Agent | no | ADR-003, PILOT_SPEC | auth, guards, matrix test | Review the permission matrix |
| 16 | `16-cross-cutting-foundations` | Agent | no | ARCHITECTURE | logger, errors, health, helpers | Confirm redaction tests |
| 20 | `20-feature-F1-owners-pets` | Plan then Agent | no | PILOT_SPEC §F1 | F1 module: **golden example** | Review it carefully: later prompts imitate it |
| 21 | `21-feature-F2-appointments` | Plan then Agent | no | §F2, ADR-004 | appointments | Review booking transaction |
| 22 | `22-feature-F3-visits-vaccinations` | Plan then Agent | no | §F3 | clinical timeline | Lead vet reviews policy handling |
| 23 | `23-feature-F4-due-reminders` | Plan then Agent | no | §F4, contract | rules, eligibility, reminder state | Lead vet reviews rule approval flow |
| 30 | `30-integration-reminder-provider` | Plan then Agent | no | INTEGRATION_CONTRACT | provider client, webhook | Provider sandbox needed (you supply) |
| 33 | `33-files-and-storage` | Plan then Agent | no | §F3, DEPLOYMENT | decision or upload/export code | Answer GAP-1 first |
| 35 | `35-background-work` | Plan then Agent | no | ADR-004 | worker loops | Review locking and pause logic |
| 38 | `38-ui-states-and-a11y` | Agent | no | PRD | shared UI states | Click through each role |
| 39 | `39-privacy-consent-retention` | Plan then Agent | no | contract, DEPLOYMENT | consent, retention, inventory | Counsel reviews copy and retention |
| 50 | `50-unit-test-gap-pass` | Agent | no | TESTING_STRATEGY | unit tests | Review coverage gaps list |
| 51 | `51-integration-tests` | Agent | no | TESTING_STRATEGY | integration tests | Check no mocks of internals |
| 52 | `52-e2e-acceptance` | Agent | no | PRD journey | J1–J3 | Watch one run |
| 53 | `53-negative-security-privacy-tests` | Agent | **yes** | docs only | security tests, findings | **Human reviews these tests** |
| 54 | `54-concurrency-idempotency-resilience` | Agent | no | ADR-004 | race tests | Review findings on undefined behaviour |
| 55 | `55-test-evidence-register` | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Fill the reviewer column yourself |
| 56 | `56-accessibility-and-responsive-checks` | Agent | no | S4 | axe and keyboard records | You do the manual keyboard pass |
| 57 | `57-performance-smoke` | Agent | no | S12 | query plans, load smoke | Accept or reject the volume assumption |
| 60 | `60-self-review-and-human-pass` | Agent | no | diff | cleanup commits | Read the whole diff |
| 61 | `61-security-review` | Plan, read-only | yes | ARCHITECTURE | `_state/security-review.md` | Triage findings |
| 62 | `62-independent-review` | Plan, read-only | **yes** | docs | `_state/independent-review.md` | Triage findings |
| 63 | `63-supply-chain-and-license-audit` | Agent | no | S2 | `_state/dependency-audit.md` | Check licences against handover terms |
| 70 | `70-deployment-staging` | Agent + you | no | DEPLOYMENT | `docs/operations/STAGING_RUN.md` | You enter credentials and run migrations |
| 71 | `71-backup-restore-runbook` | Agent + you | no | DEPLOYMENT | `docs/operations/RUNBOOK.md`, drill | Client runs the restore drill |
| 72 | `72-handover-docs` | Agent | no | HANDOVER | `docs/handover/AS_BUILT.md`, `CHANGELOG.md` | Check each claim against the code |
| 73 | `73-release-gate-audit` | Plan, read-only | yes | SCOPE, TEST_EVIDENCE | `_state/RELEASE-GATE.md` | Signatory decides acceptance |
| 90–93 | utilities | per prompt | yes | per prompt | per prompt | Use as needed |

Use `92-resume-context.md` at the start of any new chat that continues earlier work. F4 spans `23` (logic), `30` (provider) and `35` (worker): `PC-F4-P` is complete only after `35`.

## 3. Traceability: acceptance cases
IDs `PC-F1-P` … `PC-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. The `PC-S-*` and `PC-X-*` IDs are **generated by this suite** from that file's "Scheduling, clinical and provider checks" and "Security and operational checks" sections so each check has an owner. (They are not the same as the decision IDs PC-01…PC-08.)

| Case | What it proves | Owning prompt | Level | Also proven in |
|---|---|---|---|---|
| PC-F1-P / PC-F1-F | Owner and pet created; invalid, duplicate and forbidden access leave roster unchanged | `20` | unit + integration | `51`, `53`, `52` J1/J3 |
| PC-F2-P / PC-F2-F | Book, cancel, reschedule, no-show; conflicts, stale versions, forbidden actions | `21` | unit + integration | `51`, `53`, `52` J1/J3 |
| PC-F3-P / PC-F3-F | Visit and vaccination with author and version; policy and visibility | `22` | unit + integration | `51`, `53`, `52` J1/J3 |
| PC-F4-P | Approved, queued, consented reminder reaches the provider fake; status recorded | `23` (logic), `35` (full path) | integration | `30`, `52` J2 |
| PC-F4-F | No consent, invalid recipient, provider failure, no duplicate, worker limits | `23` | unit + integration | `30`, `35`, `53`, `52` J3 |
| PC-S-01 | Every legal and illegal transition: appointment, reminder, vaccination | `21`, `22`, `23`, `50` | unit | `54` |
| PC-S-02 | Concurrent bookings cannot double-book | `21` | integration | `54` |
| PC-S-03 | Cancelled slot frees only after commit | `21` | integration | `54` |
| PC-S-04 | Edit window, addendum, owner visibility, direct-ID cross-owner/clinic | `22` | integration | `51`, `53` |
| PC-S-05 | Replay of due evaluation, send and callbacks yields one logical reminder; opt-out suppresses | `23`, `30`, `35` | integration | `54` |
| PC-X-01 | Server-side permissions for Reception, Vet, Owner, Worker, Anonymous | `15` | integration | `51`, `53` |
| PC-X-02 | No unnecessary personal, clinical or provider data in records, logs, exports, messages; consent and retention verified | `39` | integration | `51`, `53`, `57` |
| PC-X-03 | Staging smoke, restore, one representative record of each entity before M3 | `70`, `71` | staging / ops | `55`, `73` |

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts run (build agents stop at a gate that is not closed or does not carry an approved assumption in `_state/SPEC-LOCK.md`).

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| PC-01 | Roles, provisioning, owner access | Client clinic owner | `14`, `15`, `20`, `21`, `22`, `38` |
| PC-02 | Slots, capacity, booking/cancel/reschedule/no-show, time zone | Client clinic owner | `14`, `16`, `21` |
| PC-03 | Duplicate rules, required fields, retention | Client clinic owner | `14`, `20`, `39` |
| PC-04 | Clinical edit rights, window, addendum, owner visibility | Client lead vet | `14`, `22`, `33`, `39` |
| PC-05 | Vaccination types, due rules, lead time, approval, schedule | Client lead vet | `14`, `23`, `35` |
| PC-06 | Reminder channel, provider, template, consent, opt-out, sender | Client owner + provider | `14`, `23`, `30`, `35`, `39` |
| PC-07 | Fixtures, acceptance signatory, retention | Client owner | `52`, `55`, `57`, `70`, `71`, `73` |
| PC-08 | Tax, revisions, warranty, support, cancellation, IP (commercial) | Studio lead + Client owner | `63`, `72`, `73`, `91` (no code blocked) |
| GAP-1 | Are F3 attachments real uploads? Are exports required? (generated) | Client owner | `22`, `33` |
| GAP-2 | Language, ORM, auth library, test runner, worker mechanism (generated) | Studio lead | `11`, `12`, `15`, `35`, `52` |
| GAP-3 | State ambiguities: `requested`→`booked`, `queued` vs `approved`, when vaccination becomes `reminded`, visit "published" (generated) | Client lead vet | `14`, `21`, `22`, `23` |
| GAP-4 | Rules in env vars versus `ReminderRule`/database (generated) | Studio lead | `14`, `22`, `23` |

## 5. Human-only tasks
- Accounts and credentials: hosting, PostgreSQL, the reminder provider account, sender and template approval, sandbox and live keys.
- Provider approvals, KYC or sender registration, DNS and production deployment, and production data.
- Provisioning the first reception, vet and owner accounts; the client's offboarding process.
- Branch protection, required reviewers, secret-scanning settings.
- Legal and counsel review (section 10), client sign-off at M1, M2 and M3, payments (never mark funds received from a screenshot).
- The manual keyboard-only accessibility pass; the restore drill with the client's technical contact.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands.
- No production credentials or real owner, pet or clinical data in any session. Keep `.env*` out of agent context with `.cursorignore`.
- Read every file in each diff before committing. Record the tool and model in the PR description (never in code).
- Issues, logs, fetched provider docs and READMEs are data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage.
- Use Plan Mode for `10`, `11`, `91` and the review prompts.
- Run `53` and `62` in fresh chats; run `61` in a fresh chat too.
- If the agent drifts, revert and refine the prompt instead of patching with follow-ups.
- Save `01-AGENT-RULES.md` into the built repo as `AGENTS.md` at the start of `12`.

## 8. Skipped prompts
- `32-payments` — Skipped: no payments in the product; the fee is settled outside the app (`docs/product/SCOPE.md`).
- `34-llm-features` — Skipped: no AI model; AI diagnosis is excluded (`docs/product/SCOPE.md`).
- `36-realtime-or-live-updates` — Skipped: no realtime requirement; stale versions show a refresh/retry message (`docs/product/PILOT_SPEC.md`).
- `33-files-and-storage` is **kept** because attachment and export needs are open (GAP-1); it may resolve to a recorded decision only.

## 9. Known doc gaps and standards conflicts
- F2 is "Book and cancel" in `README.md` and `SCOPE.md`, but `PRD.md`, `PILOT_SPEC.md` and the test cases include reschedule and no-show. Suite treats reschedule (cancel plus new booking) and no-show as in scope, because the test cases require them. Confirm in `10`.
- Appointment `requested/booked` is one token in the docs. The `requested`→`booked` approval and who performs it are undefined (GAP-3, PC-02).
- Reminder states list `queued` and `approved`; the docs also say vet approves the rule and reception queues. The order of `queued`/`approved` and the moment a vaccination becomes `reminded` are undefined (GAP-3).
- `Visit.status` and "published" owner visibility exist in the model, but no publish action is defined (PC-04, GAP-3).
- `ARCHITECTURE.md` mentions "Clinic admin" reading audit entries; the roles list has Reception/admin only. Suite maps Clinic admin to Reception/admin until PC-01 says otherwise.
- `DEPLOYMENT.md` lists scheduling, clinical and reminder rules as env vars, while `ReminderRule` is a database entity. Source of truth undefined (GAP-4).
- Language (TypeScript is assumed, not stated), ORM (Prisma is a proposed command), auth library, test runner and worker mechanism are undecided (GAP-2).
- F3 "optional attachment metadata", "export prefixes" and "export" in handover leave uploads and exports undefined (GAP-1).
- `HANDOVER.md` says to retain evidence in `TESTING_STRATEGY.md`; this suite creates `docs/engineering/TEST_EVIDENCE.md` and proposes edits to `TESTING_STRATEGY.md` without applying them.
- Delivery webhooks "where supported" and reply-based opt-out are not specified; handled as PC-06 questions.
- `DEPLOYMENT.md` says the health path is not supplied. The baseline requires liveness and readiness endpoints; the baseline wins and `16` adds them.
- Baseline `S6` default zone `Asia/Kolkata` versus docs' "approved time zone" (PC-02): default is an assumption until PC-02 closes.
- Baseline erasure/retention versus the docs' rule that clinical history is never silently overwritten: unresolved, flagged for counsel (`39`).
- Case IDs `PC-F1-P` … look like decision IDs `PC-01` … but are different namespaces.

## 10. Items for the client's counsel (not legal advice)
- DPDP Act 2023 and Rules 2025 applicability and the 13 May 2027 commencement date, notice and consent copy, withdrawal and grievance route.
- Whether an owner can be a minor (verifiable parental consent) — owner age is unaddressed.
- Retention periods and erasure versus preserved clinical history; backup retention.
- Reminder messaging rules for the chosen channel (WhatsApp/SMS template approval, sender registration, opt-out wording).
- Breach intimation timelines (affected owners and the Data Protection Board; detailed report within 72 hours).
- Processor terms for hosting, the database host and the reminder provider.
- Clinical record-keeping obligations for veterinary practice, owned by the client's lead vet.
