[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Community and reference**

This wiki is a task-oriented English guide. Keep implementation details close to the source and use wiki pages to explain workflows, choices, examples and common failures.

## Determine which source to trust

| Question | Evidence |
| --- | --- |
| What runs in a particular environment? | Timestamped status register, version response and feature checks |
| What is officially published? | GitHub release tag, assets and verification evidence |
| What does the current source implement? | Current route, domain code, tests and accepted decisions |
| What did an earlier design intend? | Dated decision, review or milestone at its stated revision |
| Which terms apply to a specific account? | That account's recorded terms and the relevant published policy |

When two documents disagree, check dates and superseding decisions. For example, ADR 0062 replaced automatic demo provisioning. CI and the current local development guide use PostgreSQL 18 even though an earlier developer-page snippet mentions 17.

## Update a page

1. Use **Edit** on GitHub or clone the separate wiki repository. Pull the latest wiki state before writing.
2. Keep titles unique, link related tasks and update the sidebar and Home when adding a page. Add source links and distinguish deployed behavior from candidate behavior.
3. Preview tables, code samples and diagrams. Verify links while signed out where possible. Use test-only data in illustrations.
4. Write a descriptive edit message. Check **Page history** to compare or recover revisions. Wiki changes are separate from application pull requests.

```bash
git clone https://github.com/algomanlife/openfund.wiki.git
cd openfund.wiki
git status
git log -5 --oneline
```

For a feature change, update versioned repository documentation first. Review the relevant wiki pages after the merge and again when a release changes public behavior. The [Documentation library](https://github.com/algomanlife/openfund/wiki/Documentation-library) links to the evolving source.

## Source references

[Documentation](https://github.com/algomanlife/openfund/blob/main/docs/development/DOCUMENTATION.md) · [Status guide](https://github.com/algomanlife/openfund/blob/main/docs/status/README.md) · [ADR 0062](https://github.com/algomanlife/openfund/blob/main/docs/decisions/0062-request-based-free-trial.md) · [Local Development](https://github.com/algomanlife/openfund/blob/main/docs/development/LOCAL_DEVELOPMENT.md)

---

[← Glossary](https://github.com/algomanlife/openfund/wiki/Glossary)　 · 　[Documentation library →](https://github.com/algomanlife/openfund/wiki/Documentation-library)
