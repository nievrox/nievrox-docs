# Security, DPDP Act 2023 & Engineering Architecture

**Official Security Page:** [https://nievrox.com/security/](https://nievrox.com/security/)  
**Privacy Policy:** [https://nievrox.com/privacy-policy/](https://nievrox.com/privacy-policy/)

NIEVROX builds multi-tenant B2B SaaS platforms with explicit data boundaries, signed webhook pipelines, and alignment with India's Digital Personal Data Protection (DPDP) Act, 2023.

## Technical Safeguards

- **Multi-Tenant Isolation:** Organization-scoped queries and PostgreSQL Row-Level Security (RLS) policies prevent cross-tenant data access.
- **Webhook & Queue Integrity:** Incoming Meta Cloud API events are verified via HMAC-SHA256 signatures and processed through durable PostgreSQL queues (`SKIP LOCKED`).
- **Transport & Secret Isolation:** Public endpoints enforce HTTPS with Strict-Transport-Security (HSTS), rolling per-IP rate limiting, and server-side environment isolation for database and API credentials.
- **DPDP Act 2023 Consent:** Lead and inquiry forms enforce explicit consent checkboxes and direct data-access/deletion handling via [https://nievrox.com/contact/](https://nievrox.com/contact/).
