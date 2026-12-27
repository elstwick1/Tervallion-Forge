# Deployment Topology

MVP: Cloudflare Pages frontend, Workers API, D1 metadata, R2 assets/exports, Clerk hosted identity, optional provider calls from Workers. Separate local, preview, and production environments.

## Export-first / BYOC
Forge control plane is Tervallion-hosted. Finished game/product deployment belongs to creator:
1. Export ZIP.
2. User deploys to chosen host.
3. Optional future repository-ready package.
4. Optional guided Cloudflare Pages integration in user-owned account with explicit authorization.

No Tervallion-funded production hosting for each creator. Temporary previews require quota, expiry, abuse controls, and cost visibility.

Secrets use Worker secret bindings or approved manager. No secrets in frontend, D1 plaintext, export, logs, or GitHub. Production gate: founder approval for paid plans, domains, provider spend, production DB migration/deploy, or persistent OAuth/token access.