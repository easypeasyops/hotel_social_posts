# hotel_social_posts

[![CI](https://github.com/easypeasyops/hotel_social_posts/actions/workflows/ci.yml/badge.svg)](https://github.com/easypeasyops/hotel_social_posts/actions/workflows/ci.yml)

The hotel social posts domain's apps, deployed on [easypeasyops/platform](https://github.com/easypeasyops/platform).
Each app lives in its own folder under `apps/`, with its code, deploy values, scripts and docs
(platform plan 3.5):

| App | What it is | Docs |
| --- | --- | --- |
| [aipostit](apps/aipostit/) | Hotel content: Claude drafts, DeepL translations, Buffer publishing; FastAPI with a Celery worker, data in Supabase | [Architecture](apps/aipostit/docs/ARCHITECTURE.md) · [Runbook](apps/aipostit/docs/RUNBOOK.md) · [Product](apps/aipostit/docs/product/) |
| [deploybot](apps/deploybot/) | A Slack command, `/<app>` in `#<app>-deploys` (Socket Mode), that runs an app's release steps (`status`, `release`, `promote`, `rollback`) through that app's repo's workflows. Which app is a setting (`APP`) | [Architecture](apps/deploybot/docs/ARCHITECTURE.md) · [Runbook](apps/deploybot/docs/RUNBOOK.md) |

**What runs where.** aipostit is off the platform since 2026-12-07
([platform #552](https://github.com/easypeasyops/platform/pull/552)): its code stays here, but
no environment runs it. deploybot runs in the platform's `deploybot-ops` namespace as
`/shortly` for [links](https://github.com/easypeasyops/links)' shortly (`APP=shortly`), from
`apps/deploybot/deploy/` here.

CI (`.github/workflows/ci.yml`) runs the platform's reusable checks on every pull request;
`ci` is the one check a merge needs. Each app runs its checks from its own folder (`uv run
pytest`, ruff, mypy; aipostit's runbook, "Development checks").

Releases are per app, from `<app>/vX.Y.Z` tags, by the workflows in `.github/workflows/`:
`bump.yml` opens the version bump PR, `tag-release.yml` tags it once merged, `release.yml`
builds, scans and attests the image and opens staging's deploy PR, and `promote.yml` and
`rollback.yml` open prod's and either environment's deploy PRs. `deploy-notice.yml` posts
each deploy to Slack. aipostit's runbook, "Cut a release", has the steps.

Secrets never go into git: an app reads its keys from the environment (locally a `.env` that
`.gitignore` keeps out; in the cluster, the platform's secret store).
