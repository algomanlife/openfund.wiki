[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

Open the [Prop terminal](https://openfi.cloud/en/prop/trade). Read the product name and selected account before interpreting any figure. Prop uses simulated execution with server-side checks.

![Prop terminal with chart and order panel](https://raw.githubusercontent.com/algomanlife/openfund/ec0c55be1903bb947914c199b07f0bbc7e729f63/docs/assets/screenshots/final-integration/prop-en-trade.png)

_Illustrative repository capture. The current layout and available controls can vary by release._

## Follow an order through the interface

| Stage | What to verify |
| --- | --- |
| Market selection | Symbol, session, price freshness, precision and contract unit |
| Preview | Side, quantity or lots, margin, leverage, protection levels and estimated charges |
| Submission | The order acknowledgement and its reference |
| Pending | Whether the order remains active, was cancelled or has filled |
| Open | Position quantity, entry, unrealized result and current protection |
| Closed | Exit reason, allocated fees and settlement in the portfolio |

A market order and a pending order have different lifecycles. A pending limit or stop can await a trigger. The engine checks the account again when the trigger is reached. A successful preview cannot reserve an execution price.

## When the network interrupts an action

1. Keep the selected account unchanged. Record the time and any displayed reference.
2. Inspect pending orders, open positions and recent history. A timeout can occur after the server commits.
3. Use the application's recovery or retry flow. Creating a second independent request can create a second action.
4. If the views disagree, refresh the account and check [service status](https://openfi.cloud/en/status) before contacting support.

A partial close produces a settled slice and leaves a smaller position. Look for both records before treating a repeated instrument name as a duplicate.

See [Execution and ledger](https://github.com/algomanlife/openfund/wiki/Execution-and-ledger) for transaction ordering and [Market data](https://github.com/algomanlife/openfund/wiki/Market-data) for quote provenance.

## Source references

[Terminal](https://github.com/algomanlife/openfund/blob/main/docs/trading/TERMINAL.md) · [Lotage](https://github.com/algomanlife/openfund/blob/main/docs/trading/LOTAGE.md) · [engine.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/engine.js) · [trading-math.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/trading-math.js)

---

[← Challenge rules](https://github.com/algomanlife/openfund/wiki/Challenge-rules)　 · 　[Portfolio and journal →](https://github.com/algomanlife/openfund/wiki/Portfolio-and-journal)
