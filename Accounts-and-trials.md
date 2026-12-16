[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

A wallet identifies a session. A trading account identifies the balances, rules and history within that session. One wallet can have multiple account records.

![Prop account dashboard](https://raw.githubusercontent.com/algomanlife/openfund/ec0c55be1903bb947914c199b07f0bbc7e729f63/docs/assets/screenshots/final-integration/prop-en-dashboard.png)

_Illustrative repository capture. The current layout and available controls can vary by release._

## Sign in and select an account

1. Open the [Prop dashboard](https://openfi.cloud/en/prop/dashboard) using the intended browser profile.
2. Check the site origin and the wallet address. Openfund uses Sign-In with Ethereum (SIWE) and requests Arbitrum One, chain ID `42161`. Read the sign-in message before signing. A sign-in message establishes a session. A transfer is a separate action.
3. Open the account selector and check the account reference, model, phase and state. When changing wallets, verify the account again before interpreting a chart or history.
4. An empty account list can be correct. Current sign-in does not automatically create the legacy `free_demo` account.

## Request a Free Trial

Open the trial option in the dashboard and review the available models and sizes. The server reports whether an existing trial or a cooldown blocks another request. The reviewed implementation uses Standard or One-phase rules, 14 days per phase, one running trial and a 72-hour cooldown between trials. Trial accounts do not earn rewards or permit withdrawals.

The trial inherits evaluation rules from its selected model. A new phase has its own clock. Record the phase and deadline shown on the account instead of counting from the wallet connection time.

## If the account looks wrong

Check the wallet, product and selected account in that order. Compare the dashboard with the same account's portfolio. Old documentation describing a practice balance created on sign-in predates the request-based trial design. A test fixture can still use legacy accounts.

Continue with [Challenge rules](https://github.com/algomanlife/openfund/wiki/Challenge-rules) or [Wallet and session model](https://github.com/algomanlife/openfund/wiki/Wallet-and-session-model).

## Source references

[ADR 0062](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0062-request-based-free-trial.md) · [Unified Accounts](https://github.com/algomanlife/openfund/blob/main/docs/trading/UNIFIED_ACCOUNTS.md) · [trials.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/trials.js) · [accounts.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/accounts.js)

---

[← Getting started](https://github.com/algomanlife/openfund/wiki/Getting-started)　 · 　[Challenge rules →](https://github.com/algomanlife/openfund/wiki/Challenge-rules)
