[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

Use the [portfolio](https://openfi.cloud/en/prop/portfolio) to reconcile recorded activity and the [journal](https://openfi.cloud/en/prop/journal) to describe decisions. Editing a notebook entry leaves financial records unchanged.

![Portfolio overview and performance history](https://raw.githubusercontent.com/algomanlife/openfund/ec0c55be1903bb947914c199b07f0bbc7e729f63/docs/assets/screenshots/final-integration/prop-en-portfolio.png)

_Illustrative repository capture. The current layout and available controls can vary by release._

## Reconcile a trade

1. Choose the account and clear search filters. Find the order by time and instrument.
2. Open the position details and identify any partially closed slices. Match each slice to the ledger before adding totals.
3. Check the opening fee allocated to that slice and its closing fee. For a gross result of 15 and fees of 2 and 1, the net result is 12. Avoid subtracting a fee again if a field already includes it.
4. Apply date, market, side and status filters. The analytical trade set can narrow while the account balance continues to describe the entire account.

**Win rate** counts positive net closes over eligible closes, including breakevens in the denominator. **Profit factor** divides gross winning amounts by the absolute value of losses. A period without losses has no finite ratio. **Observed equity** comes from recorded samples. Gaps cannot reveal the path of unrealized profit between samples.

## Back up private notes

Select the account, classification and desired filters before exporting JSON. To preserve everything, check for active search and date filters. Keep all numbered files together when the export produces multiple parts. The current source limits each part to 2 MiB.

Restore each part separately into the original product and account. The importer processes at most 50 entries per batch and skips existing IDs. If a later batch fails, earlier batches may already be committed. Correct the cause, retry and compare imported and skipped counts.

Treat backups as private. A journal JSON backup contains notebook metadata. The [CSV analyzer](https://openfi.cloud/en/tools/journal-analyzer) consumes trade rows for a separate calculation.

## Source references

[Portfolio Journal](https://github.com/algomanlife/openfund/blob/main/docs/trading/PORTFOLIO_JOURNAL.md) · [Journal Metrics](https://github.com/algomanlife/openfund/blob/main/docs/trading/JOURNAL_METRICS.md) · [journalBackup.ts](https://github.com/algomanlife/openfund/blob/main/apps/web-react/src/data/journalBackup.ts) · [portfolio.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/portfolio.js)

---

[← Trading terminal](https://github.com/algomanlife/openfund/wiki/Trading-terminal)　 · 　[Calculators and CSV →](https://github.com/algomanlife/openfund/wiki/Calculators-and-CSV)
