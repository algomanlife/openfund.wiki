[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

This page describes how the application separates order, verification, entitlement and payout records. For customer-facing steps, see [Checkout and certificates](https://github.com/algomanlife/openfund/wiki/Checkout-and-certificates).

## Follow the evidence

| Record | Question it answers | What to compare |
| --- | --- | --- |
| Purchase order | What terms were accepted? | Frozen plan, price and coupon data |
| Payment attempt | What reference was submitted? | Order identity, network, asset and transaction evidence |
| Verification result | What did the configured verifier establish? | Confirmed amount, status, source and observation time |
| Challenge account | Which entitlement was created? | Owner, plan snapshot and lifecycle state |
| Reward request | Which recorded conditions apply? | Cycle, dates, deductions, account state and review result |
| Settlement evidence | Was a transfer actually recorded? | Final reference, request identity and reconciliation state |

An order can have multiple attempts. A signed or broadcast transaction is different from a server-verified payment. When a callback, watcher and a user retry observe the same event, processing must preserve the confirmed result and avoid duplicate entitlement.

## Review a change

Use a disposable database and provider fixtures. Cover duplicate deliveries, delayed confirmation, missing provider data, interrupted restarts, expiry and manual review. Verify that an account appears once. Check historical terms separately from newly published plans.

Reward timing depends on the selected cycle and the applicable reference event. Keep simulated performance, a pending request and evidence of settlement distinct in both API responses and UI labels. Policy changes require review against stored snapshots.

## Source references

[Order Lifecycle](https://github.com/algomanlife/openfund/blob/main/docs/payments/ORDER_LIFECYCLE.md) · [Verification](https://github.com/algomanlife/openfund/blob/main/docs/payments/VERIFICATION.md) · [Coupons](https://github.com/algomanlife/openfund/blob/main/docs/payments/COUPONS.md) · [Funded Settlement](https://github.com/algomanlife/openfund/blob/main/docs/economy/FUNDED_SETTLEMENT.md) · [Treasury](https://github.com/algomanlife/openfund/blob/main/docs/economy/TREASURY.md) · [rewards.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/rewards.js)

---

[← Open Oracle](https://github.com/algomanlife/openfund/wiki/Open-Oracle)　 · 　[Home →](https://github.com/algomanlife/openfund/wiki/Home)
