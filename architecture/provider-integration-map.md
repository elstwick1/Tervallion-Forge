# Provider Integration Map

| Provider | Flow | Data | Secret handling | MVP |
|---|---|---|---|---|
| Clerk | Browser auth → Worker JWT validation | Identity claims | Publishable key frontend; secret server-side | Candidate |
| Pages | Frontend hosting | Static app | Account config | Preferred |
| Workers | API/orchestration | Requests | Bindings/secrets | Preferred |
| D1 | Worker DB | Metadata | Binding | Preferred |
| R2 | Signed upload/download | Binary files | Private bucket; signed URL | Preferred |
| AI provider | Worker adapter | Task/context/output | BYOK server-side or managed secret | Optional |
| AI Gateway | Worker→gateway→provider | AI usage | Provider config | Optional |
| Resend | Worker→email API | Recipient/content | Server secret | Optional |
| Lynk.id | Product page→checkout | SKU/price | External checkout | Initial sales |
| Midtrans | Order/checkout/webhook | Payment state | Server credentials/signature | Later |
| GitHub | User repo | Source files | Least privilege | Later |
| Storacha | Upload intended public content | Content | UCAN/service auth | Experiment |

Every integration requires current pricing/terms check, data-flow review, security design, and acceptance tests.