[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Build and integrate**

Use this path for a source checkout. For a published archive, use [Releases and deployment](https://github.com/algomanlife/openfund/wiki/Releases-and-deployment). The following example assumes a Unix-like shell, Node.js 26 with npm, Git and a local PostgreSQL 18 server. PostgreSQL 18 matches the reviewed CI jobs. Python 3 is needed for calendar and selected CMS utilities.

## 1. Install each workspace

```bash
git clone https://github.com/algomanlife/openfund.git
cd openfund
node --version
psql --version
npm ci
npm ci --include=dev --prefix apps/web-react
npm ci --prefix apps/backend
```

Root packages provide repository tooling. The React application and backend each have their own lockfile. If you work on the Oracle or desktop clients, install dependencies in those directories too.

## 2. Use a dedicated local database

The example assumes your local PostgreSQL role can create a database and connect over localhost. Choose a new name if this database already belongs to another project. Check that your shell has no inherited remote migration URL.

```bash
createdb openfund_dev
export DATABASE_URL=postgresql://localhost:5432/openfund_dev
export MIGRATION_DATABASE_URL="$DATABASE_URL"
npm run migrate --prefix apps/backend
npm run seed-plans --prefix apps/backend
```

The migration connection controls where schema changes run. Use the same local target for both variables in this example. Keep test data in a separate disposable database.

## 3. Build and start

Build once before starting a fresh backend so the generated `react/index.html` exists. Use an unused port for development. Keep a running release on 8080 undisturbed.

```bash
npm run build:web
export PORT=18080
npm start --prefix apps/backend
```

In a second terminal, check the running process.

```bash
curl -fsS http://localhost:18080/health
curl -fsS http://localhost:18080/version
```

Open `http://localhost:18080/en/home` to inspect the same-origin build. For interactive frontend work, run the following from the repository root and open `http://localhost:5173/en/home`.

```bash
VITE_BACKEND_URL=http://localhost:18080 npm run dev:web
```

If you customize the frontend origin, align the permitted sign-in domains and CORS configuration. Keep `VITE_*` values public. The app has bundled content fallbacks, while CMS-only records require Directus. For the optional calendar subprocess, use an isolated Python environment with `scripts/calendar/requirements.txt`.

Next steps are [Repository map](https://github.com/algomanlife/openfund/wiki/Repository-map), [API reference](https://github.com/algomanlife/openfund/wiki/API-reference) and [Testing and CI](https://github.com/algomanlife/openfund/wiki/Testing-and-CI).

## Source references

[Local Development](https://github.com/algomanlife/openfund/blob/main/docs/development/LOCAL_DEVELOPMENT.md) · [Database](https://github.com/algomanlife/openfund/blob/main/docs/deployment/DATABASE.md) · [Environment](https://github.com/algomanlife/openfund/blob/main/docs/deployment/ENVIRONMENT.md) · [package.json](https://github.com/algomanlife/openfund/blob/main/package.json) · [vite.config.ts](https://github.com/algomanlife/openfund/blob/main/apps/web-react/vite.config.ts)

---

[← Home](https://github.com/algomanlife/openfund/wiki/Home)　 · 　[Repository map →](https://github.com/algomanlife/openfund/wiki/Repository-map)
