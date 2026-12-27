# Payment & Commerce

## MVP
External checkout links (e.g. Lynk.id) for owned products. Forge product pages show details, preview, rights, price, and outbound checkout. Do not represent external checkout as native Forge payment.

## Native checkout later
Midtrans or another Indonesian gateway selected after current pricing, account/payout requirements, refunds, tax, and webhook review. Implement server-side order creation, unique order ID, checkout session, signature-verified webhook, idempotent event processing, order state machine, license issuance after verified payment, refund/dispute state, reconciliation and admin review.

## States
pending → paid or failed; paid → refunded or disputed. All transitions auditable. Browser query parameters never set paid.

## Delivery
External checkout follows storefront delivery; Forge fulfills separately only with reliable verified signal/manual process. Native checkout grants time-limited download and license after confirmation. Keep buyer data minimal; card data remains with provider.

## Launch gate
Live pricing/terms, legal/account requirements, support/refund policy, webhook tests, fraud controls, reconciliation, and backup/restore.