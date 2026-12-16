[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

Open Oracle turns provider observations into reference prices and market data. The central question is whether the observations describe the same economic instrument at a sufficiently recent time.

## From observations to a price

1. Provider adapters normalize market identifiers, timestamps and observations. Participating sources include Gains, Hyperliquid, GMX, dYdX and Lighter. Coverage differs by market.
2. The registry matches reviewed instruments and aliases. A similar symbol alone is insufficient evidence that two contracts measure the same exposure.
3. Eligibility rules consider source freshness, agreement, source count and market state. The pricing policy describes how the system treats outliers, splits and insufficient evidence.
4. The service publishes price records with metadata such as mode, confidence, observation time and freshness. The engine makes a separate decision about executable observations.
5. The browser can request a snapshot and follow server-sent events. Historical candles, order books and footprints each have their own provenance.

## Investigate a discrepancy

Record the exact market, elapsed time, source label and interval. Compare the catalog with the price snapshot. If the instrument is missing from the catalog, inspect inventory refreshes. If the catalog includes it but pricing is unavailable, inspect session and source eligibility. If REST is current but a chart is frozen, inspect stream delivery and subscription state.

A transport can connect without delivering usable observations. A missing price should remain unavailable. Reusing the last known mark as a new sample would conceal the gap.

## Work on the package

```bash
npm ci --prefix packages/open-oracle
npm test --prefix packages/open-oracle
npm run typecheck --prefix packages/open-oracle
```

Use deterministic pricing fixtures before optional live-provider checks. Record the rule version with any comparison.

## Source references

[Open Oracle Architecture](https://github.com/algomanlife/openfund/blob/main/docs/architecture/OPEN_ORACLE_ARCHITECTURE.md) · [Open Oracle](https://github.com/algomanlife/openfund/blob/main/docs/integrations/OPEN_ORACLE.md) · [ADR 0083](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0083-open-oracle-quorum-outliers-and-load-review.md) · [ADR 0087](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0087-open-oracle-forex-and-metal-symbol-aliases.md) · [Open-Oracle guide](https://github.com/algomanlife/openfund/blob/main/packages/open-oracle/README.md)

---

[← Execution and ledger](https://github.com/algomanlife/openfund/wiki/Execution-and-ledger)　 · 　[Commerce and rewards →](https://github.com/algomanlife/openfund/wiki/Commerce-and-rewards)
