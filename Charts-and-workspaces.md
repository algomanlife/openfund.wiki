[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

[Open Chart](https://openfi.cloud/en/openchart) provides a chart workspace outside the trading ticket. Start with a symbol and timeframe. Use a completed candle when comparing OHLC values between views. A forming candle can still change.

## Build a repeatable view

1. Set a symbol, interval and visible range. Record the timezone used to label bars.
2. Add one indicator and record its input settings. Changing lookback or source can change the first usable point.
3. Add a drawing and switch symbols. Drawings belong to their market. Layout and chart preferences have a broader workspace scope.
4. When signed in, confirm that the workspace has saved before changing devices. Reopen the same wallet and symbol to check restoration.

## Understand the layers

Vela renders charts. The Pine runtime prepares supported sources and computes indicator output for the renderer. Compatibility depends on the specific script and supported features. An indicator appearing in the catalog does not imply arbitrary scripts will behave identically across chart engines.

Live position overlays come from account state and are rebuilt separately from stored drawings. A saved workspace should never serve as a trade confirmation. For missing book levels or volume, check the source described in [Market data](https://github.com/algomanlife/openfund/wiki/Market-data).

For chart contributors, compare the same OHLC input, indicator parameters, warm-up period and last completed bar before investigating rendering differences.

## Source references

[Chart Workspaces](https://github.com/algomanlife/openfund/blob/main/docs/trading/CHART_WORKSPACES.md) · [Indicators](https://github.com/algomanlife/openfund/blob/main/docs/trading/INDICATORS.md) · [Pine Script](https://github.com/algomanlife/openfund/blob/main/docs/trading/PINE_SCRIPT.md) · [Custom Indicators](https://github.com/algomanlife/openfund/blob/main/docs/trading/CUSTOM_INDICATORS.md)

---

[← Calculators and CSV](https://github.com/algomanlife/openfund/wiki/Calculators-and-CSV)　 · 　[Market data →](https://github.com/algomanlife/openfund/wiki/Market-data)
