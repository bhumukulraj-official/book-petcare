# Cost — PetCare Connect

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹29,500
- Total in paise for payment APIs: 2950000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,900 | 590000 |
| Implement the approved pilot workflow | ₹16,225 | 1622500 |
| Acceptance tests and defect corrections | ₹4,425 | 442500 |
| Deployment instructions and handover | ₹2,950 | 295000 |
| **Total** | **₹29,500** | **2950000** |

## Payment schedule
- Advance, on accepted quote: ₹14,750 (1475000 paise)
- Final, on the agreed review gate: ₹14,750 (1475000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Clinic chain tenancy, pharmacy stock, telemedicine, automatic treatment recommendations. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| PC-01 vet/reception/owner permissions and provisioning | Client clinic owner | Open — blocker | M1; blocks access |
| PC-02 vet slots/capacity/booking/cancel/no-show/time zone | Client clinic owner | Open — blocker | M1; blocks appointments |
| PC-03 owner/pet duplicate/required fields/retention | Client clinic owner | Open — blocker | M1; blocks roster |
| PC-04 clinical-edit rights/edit window/addendum/owner visibility | Client lead vet | Open — blocker | M1; blocks clinical timeline |
| PC-05 vaccination types/due rules/reminder lead/approval/schedule | Client lead vet | Open — blocker | M1; blocks reminders |
| PC-06 reminder channel/provider/template/consent/sender | Client owner + provider | Open — blocker | M1; blocks reminders |
| PC-07 pet/appointment/vaccination fixtures, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| PC-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
