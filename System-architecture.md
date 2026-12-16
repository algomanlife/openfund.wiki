[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

Openfund serves a React application and an Express API. PostgreSQL stores durable business state. Directus manages published content. The runtime uses a single global routing model. Locale selection controls presentation, while the server resolves product and account scope.

```mermaid
flowchart TD
  Web[React website and terminal] --> API[Openfund API]
  Desktop[Open Trade] --> API
  API --> DB[(PostgreSQL)]
  API --> Engine[Simulation and evaluation]
  Engine --> DB
  Engine --> Oracle[Open Oracle]
  API --> Oracle
  Oracle --> Venues[Market data providers]
  API --> Gains[Gains account reads]
  Editors[Backstage] --> CMS[Directus]
  CMS --> DB
  Web --> Content[Published content and bundled fallback]
  CMS --> Content
  Editors --> API
```

## Which component decides?

| Question | Authority |
| --- | --- |
| Which wallet is signed in? | Verified backend session |
| Which account can be displayed? | Owned account directory and product scope |
| Did a simulated order fill? | Engine transaction and stored position records |
| Which price can the engine use? | Eligible server-side market observation |
| Did a purchase settle? | Verified order lifecycle and payment records |
| What text should visitors see? | Published content for that locale, with supported fallbacks |
| Which build is running? | The environment's version response and release evidence |

## Trace a page load

The browser resolves the locale and route, reads the session if needed and requests product context. User-specific data follows the resolved wallet and account. A market stream can update a quote without changing an account record. After a mutation, refresh the relevant account state before assuming its result.

The diagram describes logical responsibilities. A box does not necessarily correspond to a separate server or deployable service. For active resources, compare the Blueprint with [Releases and deployment](https://github.com/algomanlife/openfund/wiki/Releases-and-deployment) and the environment status register.

## Source references

[Architecture](https://github.com/algomanlife/openfund/blob/main/docs/architecture/ARCHITECTURE.md) · [Flows](https://github.com/algomanlife/openfund/blob/main/docs/architecture/FLOWS.md) · [Platform Reference](https://github.com/algomanlife/openfund/blob/main/docs/architecture/PLATFORM_REFERENCE.md) · [ADR 0071](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0071-single-global-region.md)

---

[← Repository map](https://github.com/algomanlife/openfund/wiki/Repository-map)　 · 　[Wallet and session model →](https://github.com/algomanlife/openfund/wiki/Wallet-and-session-model)
