[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

A chart displays market observations. The simulation engine decides whether a requested action is valid for an owned account. PostgreSQL records the outcome. Prop accounting is separate from external venue balances.

## Lifecycle of a simulated position

1. **Intent.** The client submits the selected account, order parameters and request identity. A retry of the same operation must preserve its identity and payload.
2. **Validation.** The backend checks account state, instrument metadata, quantities, margin, leverage and protection levels. It obtains a current server-side quote.
3. **Execution.** A market fill or a later pending-order trigger produces recorded state under account-level coordination. A competing action may have changed the position in the meantime.
4. **Management.** The engine monitors exposure and protection. An edit must account for an exit that already occurred.
5. **Settlement.** A full or partial close releases the relevant margin, records fees and realized results and updates balances. The challenge lifecycle evaluates recorded state under its applicable rules.

## Reconcile a partial close

Suppose a position of ten units has an opening charge of five units of account currency. Closing four units allocates two of the original charge to the closed slice. The six remaining units retain the other three. Apply the actual recorded closing fee to the settled slice. Use the ledger's precision when comparing results.

The shared commission package distinguishes instrument classes and snapshot policies. Consult the recorded terms before applying today's fee schedule to historical positions.

## Regression checks

Cover replay after timeout, mismatched account context, a pending trigger competing with cancellation, a partial close racing a protection exit, and an interrupted client refreshing the account. Assert persisted balances, position quantities, request results and journal metrics together.

## Source references

[engine.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/engine.js) · [trading-math.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/trading-math.js) · [portfolio.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/portfolio.js) · [index.mjs](https://github.com/algomanlife/openfund/blob/main/packages/openfund-commission/index.mjs) · [ADR 0069](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0069-trader-performance-business-model.md)

---

[← API reference](https://github.com/algomanlife/openfund/wiki/API-reference)　 · 　[Open Oracle →](https://github.com/algomanlife/openfund/wiki/Open-Oracle)
