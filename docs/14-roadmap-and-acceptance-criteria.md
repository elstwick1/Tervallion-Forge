# Roadmap & Acceptance Criteria

## Phase 0 — Foundation
Deliver docs, scope, provider registry, rights policy, architecture, decision log, risk register, master prompt. Exit when internally consistent and no paid dependency is assumed.

## Phase 1 — Export MVP
Pages frontend, Workers API, D1, R2, Clerk integration, manual/BYOK adapters, export builder.

Acceptance: sign in/out and internal profile mapping; create/edit/archive own project; server-enforced workspace isolation; upload permitted assets and metadata; rights stay unapproved until reviewed; product brief and file inventory; manual mode works with AI disabled; provider call obeys quotas and cost ceiling; ZIP includes README/license/manifest/hashes/notices; export excludes secrets/private logs/unauthorized files; safe failure/retry; cross-user tests pass; no paid service or production deployment without approval.

## Phase 2 — Owned product launch
At least one IP has verified provenance and reviewed license; listing shows exact files; checkout route tested; delivery/support/refund documented; preview matches output; purchase evidence tracked truthfully.

## Phase 3 — Native commerce
Signed webhook, idempotent order state, verified entitlement, refund/dispute, audit, reconciliation, security review.

## Phase 4 — Marketplace
Seller onboarding, rights warranty, moderation, takedown/appeal, payment split/payout, buyer license, fraud controls, support, legal review.

## MVP non-goals
Unlimited free AI/hosting; multi-vendor payout; automated Cloudflare provisioning; mandatory Canva/Firebase/Supabase/Filecoin; public UGC gallery without rights review; mobile app or app-store packaging.