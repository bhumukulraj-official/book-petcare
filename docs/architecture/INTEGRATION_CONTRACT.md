# Integration contract — Reminder provider (PetCare Connect)

Status: **proposed; provider and sandbox/live access not yet confirmed**. Owner: Client clinic owner + Studio lead. Close PC-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp/SMS provider; outbound vaccination due reminders and inbound delivery status where supported. No clinical/appointment writes by the provider. |
| Sandbox vs live | Provider test mode and synthetic owners/pets first; live only after client approval. |
| Credentials / scopes | Server-side secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique pet + vaccination + schedule rule + template version key; replay/retry cannot send a duplicate reminder. |
| Failure / timeout | Invalid recipient, denied template, timeout or rate limit leaves `failed` with sanitized retry state and no false sent/delivered. |
| Retry | Bounded backoff for transient failures; permanent failures stop for staff review. Manual retry reuses the same key. |
| Consent | Send only to eligible, opted-in owners; opt-out suppresses future sends and is recorded. Vet-approved rule and staff queue approval are required. |
| Data limits | Message contains only approved pet/vaccination/due fields; logs and exports exclude unnecessary owner/clinical/provider data. |
