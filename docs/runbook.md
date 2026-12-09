# Runbook: deploy, monitor, recover (Phase 6, Q2.2 / Q5.1)

Applies to the three Render services in `render.yaml` (system `incident-clock`, `incident-clock-tester`,
`incident-clock-frontend`) and the Postgres database `incident-clock-db`. Written against the source at
commit `a41e37a` (2026-12-07). Facts about Render come from its documentation (see `docs/resource-limits.md`);
statements marked **(unverified)** were not exercised by this team.

## 1. Deploy and redeploy

| Task | Procedure |
|---|---|
| First deploy | Render dashboard → New → Blueprint → select this repo. Enter `API_KEY` (system, frontend) and `TARGETS` (tester) when prompted; they are `sync: false` and are never committed. `DATABASE_URL` is wired from `incident-clock-db`; `FLASK_SECRET_KEY` is generated. |
| Normal redeploy | Merge to `main`. Each service has `autoDeployTrigger: checksPass`, so Render deploys only after the GitHub `ci` workflow passes on that commit. |
| Roll back | Render dashboard → service → Events → roll back to an earlier deploy (Render keeps only the two most recent previous deploys, per its free-plan docs). |
| Local run | README "Run locally" (`scripts/serve_local.sh start`). |

Startup behavior (`app/main.py` lifespan, `app/db.py` `Store.open`): the service opens a connection pool,
waits up to 30 s for the database, applies `app/schema.sql` under an advisory lock (idempotent), then logs a
`startup` event. If `API_KEY` or `DATABASE_URL` is missing the process exits with a `RuntimeError` (`app/config.py`).

## 2. Check health and identify the running release

| Question | How to check | Healthy result |
|---|---|---|
| Is the service up and the database reachable? | `GET /health` (no key) | `200 {"status":"ok"}`. `503 {"status":"DATABASE_UNAVAILABLE"}` means the app is running but cannot reach Postgres (ISSUE-08). Render also polls `/health` (`healthCheckPath`). |
| Which commit is running? | Any response header `X-Service-Version` (first 12 chars of `RENDER_GIT_COMMIT`) | Equals the commit shown in the Render dashboard / `git rev-parse --short=12`. `dev` means no commit was injected. |
| Is a request failing? | Response header `X-Request-ID`; search the Render log stream for that ID | One JSON line per request. |
| Cold start? | First request after >15 idle minutes takes about a minute | Subsequent requests are fast. Wake with `curl https://incident-clock.onrender.com/health`. |

## 3. Metrics and how to read them

The service has no metrics endpoint; the metrics are derived from the JSON log lines on stdout
(`app/logs.py`, `app/main.py` `_observe`). Bodies and `X-API-Key` are never logged.

| Audience | Metric (from the `request` log event) | How to read it |
|---|---|---|
| Customer-facing | `latency_ms` per request; share of requests under 1 s | AC-16 requires 95% under 1 s with 100 incidents. A cold start appears as one very slow first request, not a trend. |
| Customer-facing | `status` ≥ 500 rate; `error_code` = `INTERNAL_ERROR` | Any 5xx is a defect or a dependency failure. |
| Customer-facing | `/health` status | 503 = customer operations will fail with 5xx until the database returns. |
| Internal | `error_code` = `UNAUTHORIZED` count | A sudden rise suggests a client with a stale key or probing (see `docs/security.md`). |
| Internal | `event` = `unhandled_exception` with `exception` and `detail` | Root-cause entry; correlate by `request_id`. |
| Internal | `event` = `startup` / `shutdown` with `version` | Restarts and deploys; frequent `startup` events suggest crash loops or OOM restarts (limit L-02). |
| Internal | `version` field on every line | Confirms which release produced the behavior. |

There is no alerting configured (see technical debt, §6).

## 4. Recovery procedures

| Situation | Procedure | Data effect |
|---|---|---|
| Free Postgres expired (it does 30 days after creation; first expiry 2026-11-17, recreated empty 2026-11-19, next about 2026-12-19) | Create a new `incident-clock-db` (or upgrade the plan), update the system's `DATABASE_URL` if the connection string changed, redeploy. The schema is created automatically at startup. | All incidents, evidence, decisions and filings are lost on an expired free database (no backups on the free plan). |
| `/health` returns 503 | Check the database status in the Render dashboard; check for `unhandled_exception` events. Restart the system service after the database returns. | None. |
| Tester says target not allowed (400) | Add the target URL and key to the tester's `TARGETS` JSON in the dashboard and redeploy. | None. |
| Reset test data | `POST /reset` with the key (also done by `/test/setup`). Deletes project data, keeps user accounts. **Never run against data you need.** | Destroys all incident data. |
| Rotate the API key | Change `API_KEY` on the system and the frontend (and `TARGETS` on the tester, and the `TARGET_API_KEY` GitHub secret), redeploy all three. | None. Clients holding the old key get 401. |

## 5. Changes since Phase 5

New since the Phase 5 deploy (`f412b600a01d`, 2026-11-22), by `git log`: frontend screens for decisions,
corrections, deadline status, filing and timeline; tester retry on 429 during setup; a draft `users` /
`incident_users` schema and a frontend sign-in page that stays disabled until `FRONTEND_PASSWORD_HASH`
is set; `GET /incidents` returning summaries and a count (ISSUE-01). This runbook adds the metrics,
recovery and resource sections; no operational procedure from Phase 5 changed.

## 6. Open technical debt and its maintenance consequence

| Debt | Consequence |
|---|---|
| `GET /incidents` was added to `openapi/contract.yaml` while the contract still says `version: 1.0.0`, and the pod has not agreed to it | Podmates' services may not implement it; our AC-02/AC-16 count checks are only valid against services that do. Record the pod decision and bump the version. |
| The AC-02 count test still contains an unconditional `pytest.skip` (`tests/test_ac02_invalid_incident.py`) | The skip can hide a regression in the new count. Replace it with a real assertion or document why it stays. |
| No alerting or uptime monitor | Expiry, outages and cold-start regressions are noticed only when someone looks. |
| Free-plan database with no backups, 30-day expiry | Recurring data loss and a manual rebuild step every month. |
| Single shared API key; frontend login not yet enabled | See `docs/security.md`. |
| `docs/diagrams/*.png` last regenerated 2026-11-01 (a1–m4) and 2026-10-30 (t1); `docs/models.md` is newer | The PNGs can contradict the Mermaid source. Regenerate before submission. |
| Holiday list ends 2027-12-20 (ISSUE-17) | Deadline calculation is unsupported afterwards; extend `fixtures/holidays.json` and the unit-test cross-check. |
