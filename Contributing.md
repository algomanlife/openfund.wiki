[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Community and reference**

Start with [CONTRIBUTING.md](https://github.com/algomanlife/openfund/blob/main/CONTRIBUTING.md), the [code of conduct](https://github.com/algomanlife/openfund/blob/main/CODE_OF_CONDUCT.md) and the issue or proposal that describes the work. Confirm which product, data owner and release stage the change affects.

## A reviewable change

1. Start from the current `main` branch. Keep unrelated work separate and preserve other contributors' changes.
2. Reproduce the behavior with a minimal example. Add a regression test that fails for the original reason and passes after the correction.
3. Update the implementation and the relevant documentation. If you change a UI message, include the translation inventory and content registry checks.
4. Run the checks in [Testing and CI](https://github.com/algomanlife/openfund/wiki/Testing-and-CI). Inspect generated files, staged paths and any change to role, account or data boundaries.
5. Open a pull request using the repository template and a Conventional Commit title. Link related issues, explain behavior and evidence, and identify anything you could not verify.

## What reviewers need

Include an account-safe example, exact commands, expected and observed results, scope, migration implications and rollback steps. For visible changes use real screenshots from disposable test data. Label the locale, viewport and commit. Do not expose personal wallets or customer data.

Changes involving business rules, wallet sessions, payments, schema, deployment or release infrastructure require particular care and the review described in the repository policy. A green check is only one part of that process.

## Keep documentation current

The README uses structured data in `docs/readme/`. Update the source data, run `npm run docs:write`, review the output and run `npm run docs:check`. Synchronize developer documentation and translated sections when their contracts change. See [Maintaining this wiki](https://github.com/algomanlife/openfund/wiki/Maintaining-this-wiki).

## Source references

[Contributing](https://github.com/algomanlife/openfund/blob/main/CONTRIBUTING.md) · [Pull Requests](https://github.com/algomanlife/openfund/blob/main/docs/development/PULL_REQUESTS.md) · [Repository Governance](https://github.com/algomanlife/openfund/blob/main/docs/development/REPOSITORY_GOVERNANCE.md) · [Development guide Structure](https://github.com/algomanlife/openfund/blob/main/docs/development/README_STRUCTURE.md) · [Pull Request Template](https://github.com/algomanlife/openfund/blob/main/.github/pull_request_template.md)

---

[← Community and governance](https://github.com/algomanlife/openfund/wiki/Community-and-governance)　 · 　[Security and support →](https://github.com/algomanlife/openfund/wiki/Security-and-support)
