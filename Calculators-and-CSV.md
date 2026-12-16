[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

The [Tools Center](https://openfi.cloud/en/tools) runs calculations in the browser. Use the output to inspect assumptions. Account evaluation and settlement use separate backend rules.

## Reproduce a journal report

Open the [journal analyzer](https://openfi.cloud/en/tools/journal-analyzer), enter **100** as starting capital and paste the following data in chronological order.

```csv
date,symbol,pnl
2026-01-01,BTC/USD,-50
2026-01-02,BTC/USD,150
2026-01-03,BTC/USD,-60
```

The series is 100 → 50 → 200 → 140. Three trades produce a net gain of 40. The largest cash decline is 60. The largest percentage decline is 50% because the earlier fall from 100 to 50 is proportionally greater than the later fall from 200 to 140.

## Map columns deliberately

- Use `pnl` or `net pnl` for an already net result. With `gross pnl`, a separate fees column is deducted.
- To derive a result, include `side`, `entry`, `exit` and `qty`. Use an explicit long or short direction. A missing direction can leave a row unusable.
- Quote values containing separators. For portable files, use ISO dates and decimal points without thousands separators. Inspect skipped rows before comparing totals.
- The analyzer supports Latin, Persian and Arabic-Indic digits. Processing stays in the current tab. Keep your original file.

## Other tools

| Task | Calculators |
| --- | --- |
| Inspect exposure | [Position size](https://openfi.cloud/en/tools/position-size), [leverage and margin](https://openfi.cloud/en/tools/leverage-margin), [liquidation price](https://openfi.cloud/en/tools/liquidation-price) |
| Explore costs | [Perpetual PnL](https://openfi.cloud/en/tools/perp-pnl), [funding rate](https://openfi.cloud/en/tools/funding-rate) |
| Compare assumptions | [Risk and reward](https://openfi.cloud/en/tools/risk-reward), [risk of ruin](https://openfi.cloud/en/tools/risk-of-ruin) |
| Understand objectives | [Prop drawdown](https://openfi.cloud/en/tools/prop-drawdown), [consistency](https://openfi.cloud/en/tools/consistency-rule) |

A consistency calculation treats a planned day as a separate observation. With two days of 50 and 50, another day of 100 has a largest-day share of 100 / 200, or 50%.

## Source references

[toolCatalog.ts](https://github.com/algomanlife/openfund/blob/main/apps/web-react/src/data/toolCatalog.ts) · [journalCsv.ts](https://github.com/algomanlife/openfund/blob/main/apps/web-react/src/data/journalCsv.ts) · [calculators.ts](https://github.com/algomanlife/openfund/blob/main/apps/web-react/src/data/calculators.ts)

---

[← Portfolio and journal](https://github.com/algomanlife/openfund/wiki/Portfolio-and-journal)　 · 　[Charts and workspaces →](https://github.com/algomanlife/openfund/wiki/Charts-and-workspaces)
