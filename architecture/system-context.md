# System Context

```mermaid
flowchart TD
  Visitor --> Home[Tervallion Home / Portfolio]
  Home --> Forge[Tervallion Forge]
  Creator --> Forge
  Forge --> Auth[Clerk identity adapter]
  Forge --> API[Cloudflare Workers control plane]
  API --> D1[D1 metadata and rights]
  API --> R2[R2 private assets and exports]
  API --> AI[Optional AI provider / BYOK]
  Forge --> Export[ZIP / PDF / PNG / SVG / HTML5]
  Export --> Customer[Customer-owned files and deployment]
  Forge --> Checkout[Lynk.id external checkout]
  Checkout --> Buyer[Buyer]
  Forge -. later .-> Marketplace[Curated / multi-vendor Marketplace]
  Forge -. later .-> Games[Tervallion Games]
  Forge -. later .-> Gallery[Tervallion Gallery]
  Forge -. later .-> Assets[Tervallion Assets]
```

Browser→Workers is authenticated and validated. Workers→D1/R2 uses tenant checks. Provider calls transfer data only after disclosure/configuration. External checkout is not proof of payment unless a reliable signal exists. Export never includes platform secrets.