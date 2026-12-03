# ADR-001 — Next.js full-stack application with reminder worker

- **Status:** Accepted
- **Context:** PetCare Connect needs reception scheduling, vet clinical entry, owner timeline access and vaccination reminders for one clinic.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded worker for due evaluation/reminders. Keep clinical records and appointments in one deployment; no AI diagnosis, telemedicine or chain-wide service.
- **Consequences:** One deployment fits ₹29,500. The client must approve hosting and clinic workflows. Chain tenancy, pharmacy or telemedicine requires a new ADR and scope/price review.
