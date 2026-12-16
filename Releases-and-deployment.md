[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Operate and publish**

Openfund distinguishes source integration, release publication and runtime verification. A feature may have landed on `main` while the public service still runs an earlier revision.

## Determine what is running

1. Inspect [official releases](https://github.com/algomanlife/openfund/releases) for the tag and published assets.
2. Compare the [environment register](https://github.com/algomanlife/openfund/blob/main/docs/status/README.md) with the [running version](https://openfi.cloud/version). Record the observation time.
3. Compare the application version, source revision and frontend/backend match. Report a mismatch instead of combining evidence from different builds.
4. Verify the feature in its intended environment. Availability can also depend on published content, service roles and external dependencies.

## Delivery stages

| Stage | Evidence |
| --- | --- |
| Reviewed source | Pull request, checks and merge commit |
| Candidate | Build output and verification results tied to an exact revision |
| Official release | Published tag, archive and release metadata |
| Deployment | A service running the intended artifact |
| Acceptance | Recorded checks of the actual user flow and environment |

The global deployment uses Render services and PostgreSQL. Read the active `render.yaml` and the current environment register before relying on a historical deployment example. The primary website is `openfi.cloud`. Historical regional aliases do not identify separate active trading environments.

## Plan a rollback

Record the previous verified artifact, configuration changes and database compatibility before rollout. Check whether the older application can read the updated schema. A code rollback does not reverse payments or other persisted activity. Follow the rollback runbook and verify version, health and representative reads after recovery.

Use [Service health](https://github.com/algomanlife/openfund/wiki/Service-health) for incident triage. Release publication, production migration and deployment are separate owner-controlled actions.

## Source references

[Status guide](https://github.com/algomanlife/openfund/blob/main/docs/status/README.md) · [Releases](https://github.com/algomanlife/openfund/blob/main/docs/deployment/RELEASES.md) · [Rollback](https://github.com/algomanlife/openfund/blob/main/docs/deployment/ROLLBACK.md) · [Render](https://github.com/algomanlife/openfund/blob/main/docs/deployment/RENDER.md) · [render.yaml](https://github.com/algomanlife/openfund/blob/main/render.yaml) · [release.yml](https://github.com/algomanlife/openfund/blob/main/.github/workflows/release.yml)

---

[← Testing and CI](https://github.com/algomanlife/openfund/wiki/Testing-and-CI)　 · 　[Service health →](https://github.com/algomanlife/openfund/wiki/Service-health)
