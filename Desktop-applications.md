[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

Openfund has two desktop application directories. Choose by the workspace you need and check release assets for actual platform availability.

| Application | Purpose | Source |
| --- | --- | --- |
| Open Trade | Multi-chart desktop workspace with account-aware views | `apps/open-trade` |
| Open Chart desktop | Dedicated window for the hosted Open Chart experience | `apps/open-chart-app` |

## Install and verify

Start at [Apps](https://openfi.cloud/en/apps) or [GitHub Releases](https://github.com/algomanlife/openfund/releases). Check the platform, architecture, channel, version and any published verification information. A source archive and a signed desktop installer have different purposes. If an installer is unavailable for your platform, use the browser product where available.

## Diagnose differences

For Open Trade, record the app version and selected backend. Check the selected wallet, product and account before comparing charts. Independent chart panels can display different symbols or timeframes. A retained snapshot marked outdated reflects a previous successful read.

Open Chart desktop loads web content. If it shows an offline page, compare the same origin in a browser and check the [status page](https://openfi.cloud/en/status). A network connection alone cannot prove the hosted page is healthy.

Developers can run application tests independently. Use each application's lockfile. Native packaging and signing require their own platform-specific verification.

## Source references

[Open-Trade guide](https://github.com/algomanlife/openfund/blob/main/apps/open-trade/README.md) · [Open-Chart-App guide](https://github.com/algomanlife/openfund/blob/main/apps/open-chart-app/README.md) · [ADR 0030](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0030-open-trade-desktop.md)

---

[← Checkout and certificates](https://github.com/algomanlife/openfund/wiki/Checkout-and-certificates)　 · 　[Home →](https://github.com/algomanlife/openfund/wiki/Home)
