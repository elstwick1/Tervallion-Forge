# Data Model & Database

D1 stores relational metadata; R2 stores binary content. Schema/migrations require review before production.

## Core entities
users; workspaces; workspace_members; projects; ip_records; assets; asset_sources; products; product_versions; licenses; exports; checkout_links; orders; usage_events; audit_logs.

## Key fields
Users map external auth issuer/subject to internal ID. Projects carry workspace, owner, product type, brief, lifecycle. IP records include creator, provenance, evidence, rights status. Assets include R2 key, filename, MIME, size, checksum, source/license, scan status. Products include SKU, description, category, price, listing state. Versions hold manifest/hash/changelog. Licenses bind buyer/order to product version and rights. Exports hold format, object key, checksum, expiry, status. Orders hold provider reference, amount/currency/state. Usage records provider and billing owner. Audit logs capture actor/action/object/outcome without secrets.

## Statuses
Project: draft, in_progress, review, ready, archived. IP: unverified, documented, blocked, approved_for_use. Asset: uploaded, processing, ready, rejected, deleted. Product: draft, review, published, unlisted, retired. Export: queued, building, ready, failed, expired. Order: pending, paid, failed, refunded, disputed.

Rights never default to approved because a file exists. Use opaque IDs, uniqueness constraints, tenant boundaries, minimal buyer data, no card data, migrations, backups, and documented retention/deletion.