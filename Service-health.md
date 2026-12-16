[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Operate and publish**

Start with the [public status page](https://openfi.cloud/en/status). Record the affected product, time and timezone. Check the most recent observation before interpreting an uptime percentage.

## Read the signals

| Signal | What it establishes | What still needs checking |
| --- | --- | --- |
| `GET /live` | The process responds | Database, market data and product flows |
| `GET /health` | The bounded database check responds | Upstream services and application-level behavior |
| `GET /ready` | Readiness details including reported market information | Freshness of the exact instrument |
| `GET /version` | Build identity | Whether the feature is enabled and working |
| `GET /api/status` | Aggregated component observations and incidents | Coverage gaps and the latest sample |
| Oracle prices and stream | Snapshot availability and delivery | Whether a particular observation is eligible |

## Example incident

The dashboard opens but the chart stops moving. First inspect the market session. Then compare the latest price timestamp with the stream's last useful event. If both are stale, inspect upstream coverage. If the snapshot is current and events stopped, narrow the investigation to delivery and client reconnection. Database health alone cannot settle the question.

## Understand gaps

The status monitor records observations by minute. Product states are derived from component states. Outside probes can fill gaps after an interruption. Uptime and coverage answer different questions. For example, 55 healthy minutes among 55 measured minutes in one hour gives 100% observed uptime with only 55 of 60 minutes covered.

An unobserved interval is unknown. The current source separates incidents after a silence longer than 30 minutes. Historical incident durations depend on available observations.

For a support report, attach the UTC window, relevant component and observed build. Exclude session information, operator credentials and raw provider URLs containing private parameters.

## Source references

[Operations guide](https://github.com/algomanlife/openfund/blob/main/docs/operations/README.md) · [ADR 0085](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0085-public-service-status-page.md) · [ADR 0086](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0086-status-probe-in-a-second-region.md) · [service-status.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/service-status.js) · [index.mjs](https://github.com/algomanlife/openfund/blob/main/packages/status-probe/index.mjs)

---

[← Releases and deployment](https://github.com/algomanlife/openfund/wiki/Releases-and-deployment)　 · 　[Troubleshooting →](https://github.com/algomanlife/openfund/wiki/Troubleshooting)
