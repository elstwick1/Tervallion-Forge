# Security & Privacy

## Threats
Cross-user access, malicious uploads, credential leakage, free AI/export abuse, fake payment state, IP infringement, provider compromise, and excessive retention.

## Controls
- Verify Clerk JWT/session server-side and map to internal user.
- Enforce role and workspace ownership on every API and file access.
- Validate schemas, sizes, MIME; sanitize names; reject path traversal and unsafe archives.
- Rate-limit generation, upload, export, and public endpoints.
- Private R2 buckets; short-lived signed URLs; separate public previews.
- Server-side secrets only; rotate/revoke; never return credentials.
- Verify signed payment webhook and idempotency when native payment exists.
- CSRF/origin protections and strict CORS as applicable.
- Logs omit secrets, payment data, and unnecessary content.
- Backups, restore tests, dependency review, incident plan before production.
- Takedown/report/appeal before public UGC marketplace.
- Prompts/uploads are untrusted; no prompt can override platform policy or access secrets.

## Privacy
Publish truthful notice of collected data, purpose, providers, retention, deletion, and contact. Minimize personal data. Disclose when files/prompts go to external AI. Review provider retention/training terms. Define deletion for account, workspace, assets, exports, order refs, and audit logs. Obtain legal review of Indonesian privacy, consumer, tax, and digital-product obligations before broad launch.

## Launch gate
No public paid launch before auth, tenant isolation, private file access, export integrity, rights gate, payment verification if native, privacy notice, terms, support, and backup/restore tests.