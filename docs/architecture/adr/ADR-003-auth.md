# ADR-003 — Reception, vet and owner authorization

- **Status:** Accepted
- **Context:** Reception manages roster/appointments, vets own clinical entries and reminder rules, and owners may only see their own pets and published timeline.
- **Decision:** Use one maintained authentication mechanism with secure sessions and clinic-scoped authorization. Reception manages owners/pets/appointments and queues approved reminders; vets create/edit clinical records under PC-04 and approve reminder rules; owners read own pets/appointments/timeline and manage opt-in. Worker may evaluate/send approved reminders but cannot create clinical records or approve its own rules. Anonymous access is denied.
- **Consequences:** No public pet lookup or cross-owner access is built. The client must own provisioning/offboarding. Multi-clinic or owner self-service clinical edits need a new ADR and price.
