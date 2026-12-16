[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

Openfund uses Sign-In with Ethereum to associate a wallet address with a server session. The same identity can have multiple product-specific account references.

## Request sequence

1. The client requests a nonce from `POST /auth/nonce`.
2. The wallet signs the site-specific sign-in message. The client submits the message and signature to `POST /auth/verify`.
3. The server verifies the sign-in and establishes the session. The client reads `GET /auth/me` and `GET /accounts`.
4. The selected product resolves its context. A Prop challenge can have both a challenge reference and an underlying trading account identifier. Use the identifier required by the operation.
5. `POST /auth/logout` ends the server session. A wallet disconnect and a server logout are separate events that clients need to reconcile.

## Client implementation checklist

- Bind asynchronous work to the current session, product and account. Ignore results from an earlier selection.
- Clear old private views when a wallet changes. Restore a saved selection only after the new account directory confirms it belongs there.
- Display the account reference near any action that changes state. Preserve the original request identity when recovering a pending action.
- Keep sign-in messages, signatures and session material out of issue reports, analytics, screenshots and chart workspaces.

For local integration, the browser origin and configured sign-in domain must agree. A successful connection to a wallet does not mean the backend has established a session. Check the session response before debugging product requests.

## Source references

[Identity](https://github.com/algomanlife/openfund/blob/main/docs/wallet/IDENTITY.md) · [Wallet Authentication](https://github.com/algomanlife/openfund/blob/main/docs/architecture/WALLET_AUTHENTICATION.md) · [server.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/server.js) · [desktop-model.mjs](https://github.com/algomanlife/openfund/blob/main/apps/open-trade/src/desktop-model.mjs)

---

[← System architecture](https://github.com/algomanlife/openfund/wiki/System-architecture)　 · 　[API reference →](https://github.com/algomanlife/openfund/wiki/API-reference)
