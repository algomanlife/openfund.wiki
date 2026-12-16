[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

This page maps the first-party application routes at the reviewed source revision. Route handlers and their tests define the full request and response contracts. Availability depends on the running build and configured providers.

## Public reads

| GET path | Use |
| --- | --- |
| `/version` | Identify the running build and revision |
| `/health` and `/ready` | Check service health and readiness |
| `/api/status` | Read product status, observations and incidents |
| `/api/oracle/markets` | Inspect the market catalog |
| `/api/oracle/overview` | Read market summary data |
| `/api/oracle/prices` | Fetch a point-in-time price list |
| `/api/oracle/stream` | Subscribe to server-sent price events |
| `/api/oracle/markets/:market/candles` | Request bars with interval, from and to parameters |

Try a small read against your [Local development](https://github.com/algomanlife/openfund/wiki/Local-development) instance.

```bash
BASE=http://localhost:18080
curl -fsS "$BASE/version"
curl -fsS "$BASE/api/status" | head -c 800
curl -fsS "$BASE/api/oracle/markets" | head -c 800
```

The last two examples intentionally display only a prefix of the response. Remove the pipe before parsing JSON. A provider can be unavailable even if the application itself is ready.

## Session-bound requests

Use the authenticated application for these reads. Replace `:product` with `prop` or `perpetual` only where supported.

| Method and route | Scope and behavior |
| --- | --- |
| `GET /accounts` | Account directory for the verified user |
| `GET /trials` | Trial models, eligibility and current limits |
| `GET /products/:product/context` | Product identity and capabilities |
| `GET /products/prop/overview` | Account values, metrics, curves and calendar |
| `GET /products/prop/buckets` | Analytics grouped by trade attributes |
| `GET /products/prop/trades` | Filtered trade history with limit and offset |
| `GET /products/perpetual/gains` | Read-only venue records with provider pagination |
| `GET /products/:product/journal` | Scoped notebook entries |
| `POST /products/:product/journal/import` | Versioned import with account checks and up to 50 entries per batch |

For example, `/products/prop/trades?market=BTC&status=closed&limit=20&offset=0` selects the first page of matching closed positions. Use a provider cursor for Gains history. A notebook entry ID, an order ID and a position ID are different identifiers.

Inspect response status and the application's error code. Handle an expired session, an invalid filter, a conflicting version and an upstream outage separately. Never infer a successful write from a lost response.

## Source references

[server.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/server.js) · [products.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/products.js) · [open-oracle.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/open-oracle.js) · [service-status.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/service-status.js) · [Product Terminals](https://github.com/algomanlife/openfund/blob/main/docs/architecture/PRODUCT_TERMINALS.md)

---

[← Wallet and session model](https://github.com/algomanlife/openfund/wiki/Wallet-and-session-model)　 · 　[Execution and ledger →](https://github.com/algomanlife/openfund/wiki/Execution-and-ledger)
