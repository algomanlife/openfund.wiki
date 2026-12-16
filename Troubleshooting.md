[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Operate and publish**

Start with the smallest check that can distinguish two explanations. Avoid repeating a state-changing action while its original outcome is unknown.

| Symptom | First check | Next step |
| --- | --- | --- |
| Signed in but no Prop account | Check wallet and trial eligibility | [Accounts and trials](https://github.com/algomanlife/openfund/wiki/Accounts-and-trials) |
| Order request timed out | Inspect pending orders, positions and history | [Trading terminal](https://github.com/algomanlife/openfund/wiki/Trading-terminal) |
| Portfolio total differs from a chart | Align account, closed slices, fees and filters | [Portfolio and journal](https://github.com/algomanlife/openfund/wiki/Portfolio-and-journal) |
| Journal rejects a backup | Check product, account, format and part size | Restore each original JSON part separately |
| CSV amount looks wrong | Check delimiter, column mapping, gross versus net and row order | [Calculators and CSV](https://github.com/algomanlife/openfund/wiki/Calculators-and-CSV) |
| Chart shows a price but no volume | Inspect venue coverage and timeframe | [Market data](https://github.com/algomanlife/openfund/wiki/Market-data) |
| Perpetual data is missing | Check availability, network, address and snapshot age | [Perpetual and Gains](https://github.com/algomanlife/openfund/wiki/Perpetual-and-Gains) |
| A payment is still pending | Reopen the same order and read its latest state | [Checkout and certificates](https://github.com/algomanlife/openfund/wiki/Checkout-and-certificates) |
| A page still shows older copy | Check publication, language, fallback and cache | [Localization and editing](https://github.com/algomanlife/openfund/wiki/Localization-and-editing) |
| Backend startup reports a missing index | Check for generated `react/index.html` | Run `npm run build:web` from the root |
| CI reports stale files | Run the generated-output check and inspect the diff | [Testing and CI](https://github.com/algomanlife/openfund/wiki/Testing-and-CI) |

## Prepare a useful report

Use [Contact](https://openfi.cloud/en/contact) for account-specific questions. Use [GitHub Issues](https://github.com/algomanlife/openfund/issues) for reproducible public defects. A concise report includes the page, build, browser or platform, timezone, expected result, actual result and minimal steps with synthetic data.

Keep account references and payment evidence in a private support conversation. For suspected vulnerabilities, use [Security and support](https://github.com/algomanlife/openfund/wiki/Security-and-support) instead of a public issue. Check [service status](https://openfi.cloud/en/status) before treating a shared outage as a problem unique to one account.

## Source references

[Support](https://github.com/algomanlife/openfund/blob/main/SUPPORT.md) · [Operations guide](https://github.com/algomanlife/openfund/blob/main/docs/operations/README.md) · [Local Development](https://github.com/algomanlife/openfund/blob/main/docs/development/LOCAL_DEVELOPMENT.md)

---

[← Service health](https://github.com/algomanlife/openfund/wiki/Service-health)　 · 　[Home →](https://github.com/algomanlife/openfund/wiki/Home)
