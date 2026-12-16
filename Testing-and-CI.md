[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Operate and publish**

Choose a check based on the behavior being changed. Start with a narrow reproduction, then include adjacent consumers. A passing TypeScript build alone cannot verify a database transition or a translation inventory.

## Common checks

Run from the repository root after [Local development](https://github.com/algomanlife/openfund/wiki/Local-development) setup.

```bash
npm run typecheck
npm run generate -- --check
node scripts/ci/check-cycles.mjs
npm run test:web
npm run build:web
npm run docs:check
```

| Change | Additional evidence |
| --- | --- |
| Browser calculations | Known input/output pairs, fees, signs, empty values, localized digits and bounds |
| React interaction | `npm run test:components --prefix apps/web-react` with loading, stale replies, failure and recovery |
| Backend behavior | Targeted Node tests with isolated PostgreSQL and a separate test process where required |
| Pricing | Oracle package fixtures, stale feeds, market identity and provider recovery |
| Desktop | Unit tests plus platform-specific packaging and startup checks |
| Editorial content | Translation inventory, registry, public reads and rendered fallback |
| Documentation | Generated README, status, links, language and Markdown checks |

## Example database test

Use a new disposable database. The following commands run a focused service-status test whose fixtures reset status tables. Never use a development database containing records you want to keep.

```bash
createdb openfund_wiki_test
export DATABASE_URL=postgresql://localhost:5432/openfund_wiki_test
export MIGRATION_DATABASE_URL="$DATABASE_URL"
npm run migrate --prefix apps/backend
npm run test:status --prefix apps/backend
```

For HTTP suites set `TEST_BACKEND_URL` to a disposable server on a separate port. Check the specific suite's setup, seed data and test-mode prerequisites. Confirm market readiness before assertions that depend on live-shaped fixture data.

## Read a failed run

Open the first failed step in [GitHub Actions](https://github.com/algomanlife/openfund/actions). Record the job, commit, command and first relevant error. Reproduce stale generated files with the check above. A cancelled hosted job that never acquired a runner is different from a failing assertion. Retry infrastructure failures on the same revision and retain the original log.

## Source references

[Testing](https://github.com/algomanlife/openfund/blob/main/docs/development/TESTING.md) · [Ci](https://github.com/algomanlife/openfund/blob/main/docs/development/CI.md) · [ci.yml](https://github.com/algomanlife/openfund/blob/main/.github/workflows/ci.yml) · [generate.mjs](https://github.com/algomanlife/openfund/blob/main/scripts/ci/generate.mjs)

---

[← Localization and editing](https://github.com/algomanlife/openfund/wiki/Localization-and-editing)　 · 　[Releases and deployment →](https://github.com/algomanlife/openfund/wiki/Releases-and-deployment)
