[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Explore Openfund**

A challenge is a versioned set of objectives and constraints tied to an account. The public catalog helps compare plans. For an account already in progress, start with the rules recorded for that account.

## Compare plans

Open [Challenges](https://openfi.cloud/en/challenges), the [Rulebook](https://openfi.cloud/en/rulebook) and [Trading objectives](https://openfi.cloud/en/trading-objectives). Compare the same model and account size across all three views.

| Question | What to inspect |
| --- | --- |
| What ends this phase? | Target, minimum trading days, phase count and time limits |
| How is daily loss measured? | Day boundary, starting reference and the value being checked |
| Can the total loss floor move? | Static or trailing drawdown and any lock condition |
| What else can affect eligibility? | Open exposure, holding periods, news windows, consistency and inactivity |
| Which terms apply later? | Account stage, selected reward cycle and any recorded deductions |

## Read a decision

A profitable balance alone cannot establish a pass. Open exposure can affect equity. A time condition can still be unmet. A reported maximum historical drawdown is a different measurement from the remaining room under an account rule.

For example, a historical equity path of 100 → 80 → 120 experienced a 20% decline from its first peak. The final peak does not change that earlier decline. The account's allowed loss still depends on its own rule definition.

For an unexpected phase change, record the account reference privately, the rule name, the displayed timestamps with timezone and the last relevant trade. Compare the event timeline with [Portfolio and journal](https://github.com/algomanlife/openfund/wiki/Portfolio-and-journal). Keep private account information out of public GitHub reports.

## Source references

[Product Rules](https://github.com/algomanlife/openfund/blob/main/docs/product/PRODUCT_RULES.md) · [plan-catalog.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/plan-catalog.js) · [evaluation.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/evaluation.js) · [conduct.js](https://github.com/algomanlife/openfund/blob/main/apps/backend/conduct.js)

---

[← Accounts and trials](https://github.com/algomanlife/openfund/wiki/Accounts-and-trials)　 · 　[Trading terminal →](https://github.com/algomanlife/openfund/wiki/Trading-terminal)
