[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

The Perpetual integration reads native Gains records for the signed-in wallet on Arbitrum One. The public interface can hide this product. Developers can inspect the integration without implying that live order execution is available.

## Interpret a snapshot

- **Positions and pending orders** come from the wallet's open-trade data. Trading variables supply pair names and collateral precision.
- **History** contains venue events. One partial close is an event and may represent only part of a trade.
- **Statistics** can describe a broader period than the retrieved page. Check the filters and cursor before comparing totals.
- **Collateral** determines the unit. Keep DAI and other collateral amounts separate. Preserve an unknown value if the source did not provide one.

The history view can page through records. Recent-event analytics summarizes the retrieved history window. The desktop view can show only the most recent page and point users to the web history.

## When data is delayed

Inspect the snapshot timestamp and the provider freshness label. A disconnected client may retain a previous verified snapshot. Reconnecting the wallet does not update an upstream service. Avoid treating a missing response as an empty account.

The proposed execution lifecycle is documented separately as an RFC. Simulation fixtures used by browser tests do not enable live trading. Prop accounts and Perpetual records have distinct ownership and accounting paths.

## Source references

[Perpetual](https://github.com/algomanlife/openfund/blob/main/docs/trading/PERPETUAL.md) · [Gains](https://github.com/algomanlife/openfund/blob/main/docs/integrations/GAINS.md) · [Perpetual Execution Rfc](https://github.com/algomanlife/openfund/blob/main/docs/architecture/PERPETUAL_EXECUTION_RFC.md) · [gains-portfolio.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/gains-portfolio.js)

---

[← Market data](https://github.com/algomanlife/openfund/wiki/Market-data)　 · 　[Checkout and certificates →](https://github.com/algomanlife/openfund/wiki/Checkout-and-certificates)
