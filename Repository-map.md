[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

Follow a user action from the route to its data owner before deciding where to edit. These directories have independent build and test responsibilities.

| Directory | Responsibility | Start here |
| --- | --- | --- |
| `apps/web-react` | Public website, localized routes, terminal, account flows | `src/main.tsx` and the relevant `src/features` directory |
| `apps/backend` | Express application, sessions, trading, evaluation, commerce and data | `server.js`, domain modules and `schema.sql` |
| `apps/backstage` | Owner operations, CMS content and publishing tools | `operations/` and `scripts/` |
| `apps/open-trade` | Electron trading workspace | `electron/` and `src/main.tsx` |
| `apps/open-chart-app` | Standalone chart window | `electron/main.cjs` |
| `apps/status-probe` | Independent reachability check | `server.js` |
| `packages/open-oracle` | Market identity, aggregation and pricing | `src/` and `tests/` |
| `packages/openfund-charts`, `openfund-footprint`, `openfund-gains-adapter` | Rendering, order flow, feed adaptation | Provider implementations and chart fixtures |
| `packages/plan-validation`, `openfund-commission` | Shared plan and fee definitions | Pure rules and consumers |
| `packages/site-search`, `cms-client` | Search and published content | Client and indexing functions |
| `packages/openfund-certificates`, `openfund-chain-records` | Event evidence and records | Package contracts and backend adapters |
| `packages/openfund-protocol` | Dormant imported source | Read its provenance and scope before proposing work |
| `scripts/`, `e2e/`, `.github/workflows/` | Tooling, browser scenarios and automation | Commands in the root package manifest |
| `docs/`, `vendor/`, `third_party/` | Contracts, source provenance and upstream code | Documentation index and notices |

## Three example changes

- A missing trading instrument can involve catalog normalization, the server projection, a streamed update and the chart adapter. Start with [Open Oracle](https://github.com/algomanlife/openfund/wiki/Open-Oracle).
- A wrong localized label can come from a published translation or a bundled fallback. Start with [Localization and editing](https://github.com/algomanlife/openfund/wiki/Localization-and-editing).
- A mismatch between account totals and filtered history can be intentional. Inspect the account-wide fields and the filtered trade set separately in [Execution and ledger](https://github.com/algomanlife/openfund/wiki/Execution-and-ledger).

The built `react/` folder is disposable. Make changes in source and regenerate derived outputs.

## Source references

[Docs guide](https://github.com/algomanlife/openfund/blob/main/docs/README.md) · [Tech Stack](https://github.com/algomanlife/openfund/blob/main/docs/architecture/TECH_STACK.md) · [Engineering Reference](https://github.com/algomanlife/openfund/blob/main/docs/development/ENGINEERING_REFERENCE.md) · [Overview](https://github.com/algomanlife/openfund/blob/main/docs/protocol/OVERVIEW.md)

---

[← Local development](https://github.com/algomanlife/openfund/wiki/Local-development)　 · 　[System architecture →](https://github.com/algomanlife/openfund/wiki/System-architecture)
