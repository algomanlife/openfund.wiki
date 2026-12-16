[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

The [Markets page](https://openfi.cloud/en/markets) combines observations with different owners and update rates. Read the market identifier, data source, timestamp and unit together.

| Display | Meaning | Common interpretation error |
| --- | --- | --- |
| Mark or reference price | Latest eligible valuation for an instrument | Assuming it represents an executed trade |
| OHLC candle | Price observations grouped into one interval | Comparing different timezones or incomplete bars |
| Order book | Resting liquidity from the named venue | Treating it as a consolidated executable book |
| Footprint | Traded flow on supported venue mappings | Inferring buy and sell volume from price changes |
| Funding | Published rate and sampled history | Treating an unobserved hour as zero |
| Radar | Observed activity from the named source | Inferring another user's Openfund position |

## Why two views can differ

A chart can use an Open Oracle reference price while a footprint uses Hyperliquid flow for a mapped market. A book can move without a trade. Funding history is sampled by Openfund and can begin later than price history. A market can also have a quote while an independent provider lacks volume or depth.

When comparing records, align the base and quote asset, source, event time, aggregation interval and currency. Check the [calendar](https://openfi.cloud/en/news) for time-sensitive events and [status](https://openfi.cloud/en/status) for interruptions. Keep missing observations separate from genuine zero values.

Read [Open Oracle](https://github.com/algomanlife/openfund/wiki/Open-Oracle) for eligibility and stream behavior.

## Source references

[Markets Page](https://github.com/algomanlife/openfund/blob/main/docs/integrations/MARKETS_PAGE.md) · [Footprint](https://github.com/algomanlife/openfund/blob/main/docs/integrations/FOOTPRINT.md) · [Gains Depth](https://github.com/algomanlife/openfund/blob/main/docs/integrations/GAINS_DEPTH.md) · [Hyperliquid Radar](https://github.com/algomanlife/openfund/blob/main/docs/integrations/HYPERLIQUID_RADAR.md) · [Economic Calendar](https://github.com/algomanlife/openfund/blob/main/docs/integrations/ECONOMIC_CALENDAR.md)

---

[← Charts and workspaces](https://github.com/algomanlife/openfund/wiki/Charts-and-workspaces)　 · 　[Perpetual and Gains →](https://github.com/algomanlife/openfund/wiki/Perpetual-and-Gains)
