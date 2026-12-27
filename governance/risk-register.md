# Risk Register

| Risk | Impact | Mitigation | Status |
|---|---|---|---|
| Product demand absent | High | Launch small owned SKU set; measure sales | Open |
| Unbounded AI cost | High | BYOK/manual, quotas, ceiling, kill switch | Design |
| Provider free tier changes | Medium/high | Recheck terms; adapter; cost alerts | Open |
| IP infringement/unclear rights | High | Provenance, license evidence, rights gate, takedown | Design |
| Canva/license misuse | High | Review terms and exact output; no standalone resale | Open |
| Cross-tenant leak | Critical | Server owner checks, tests, private R2 | Design |
| Fake payment confirmation | High | Signed webhook/idempotent state later | Design |
| Download abuse | Medium | Expiry, quotas, entitlement later | Design |
| Marketplace fraud | High | Delay marketplace; seller/moderation/payout controls | Deferred |
| Hosting abuse/cost | High | Export-first; limited preview | Design |
| AI copyright assumptions | High | Human review; no blanket rights claim | Design |
| Privacy/provider exposure | High | Minimize, disclose, provider review | Design |
| Support burden | Medium | README, FAQ, policy | Open |
| Docs/build divergence | Medium | Status labels and implementation report | Open |

Risk is not resolved merely by listing it.