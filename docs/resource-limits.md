# Resource-limit inventory and behavior at each limit (Phase 6, Q5.2 / Q5.3)

Deployment: three Render **free** web services and one **free** Postgres (`render.yaml`, region ohio).
Sources: [R1] Render, "Deploy for Free", https://render.com/docs/free; [R2] Render pricing,
https://render.com/pricing; [R3] Render, "From side project to production", https://render.com/articles/from-side-project-to-production-scaling-your-first-app.
Accessed 2026-12-09 through a search tool; the full pages were not fetched here, so every Render value should be
re-checked against the live page before submission. Code values are read from this repository at `a41e37a`.

**Evidence labels:** *doc* = provider documentation, *config* = our configuration/code, *analysis* = our reasoning,
*not exercised* = never triggered by us. Nothing in this file is a measurement unless it says so. Third-party
pages disagree about free-Postgres lifetime (30 vs 90 days); the official docs [R1] say 30 days and our database
did expire on 2026-11-17, about 30 days after creation, which is consistent with 30.

## Q5.2 Inventory

| ID | Resource / component | Value and units | Source | Enforcement, reset | Kind |
|---|---|---|---|---|---|
| L-01 | Instance hours, all free web services in the workspace | 750 h per month, resets at the start of each month, no rollover | [R1] doc | Render | Hard quota (consequence at exhaustion: see Q5.3, **unverified wording**) |
| L-02 | Memory, each free web service | 512 MB | [R2][R3] doc | Render container limit | Hard limit |
| L-03 | CPU, each free web service | 0.1 CPU | [R2][R3] doc | Render | Hard limit |
| L-04 | Idle spin-down, each free web service | Spins down after 15 min without inbound traffic; spin-up up to about 1 min | [R1] doc | Render | Platform behavior, no reset |
| L-05 | Database storage, free Postgres | 1 GB | [R1][R3] doc | Render | Hard limit |
| L-06 | Database lifetime, free Postgres | Deleted 30 days after creation; no backups | [R1][R3] doc; observed 2026-11-17 | Render | Hard expiry; restart by re-creating |
| L-07 | Database connections, free Postgres | 100 | [R3] doc | Postgres server | Hard limit |
| L-08 | Our connection pool (system) | min 1, max 5 | `app/db.py` config | psycopg-pool | Soft: requests wait for a free connection |
| L-09 | Container filesystem | Ephemeral; lost on redeploy, restart, spin-down | [R1] doc | Render | Hard property. The service stores nothing on disk (all state is in Postgres) |
| L-10 | Outbound bandwidth and build-pipeline minutes | Included monthly allotments; **value unknown to us** | [R1] doc (existence only) | Render | Unknown; not labeled unlimited |
| L-11 | Request time per HTTP request on Render | **Unknown to us** (not found in the sources read) | n/a | Render edge | Unknown |
| L-12 | Tester time limits | request 60 s, setup 120 s, run 600 s (env-overridable) | `tester/main.py` config | Tester code | Soft (our own timeouts) |
| L-13 | Service-initiated traffic and API rate limits | A free-plan "service-initiated traffic threshold" exists [R1]; value unknown. No rate limiting in our code. | [R1] doc | Render | Unknown / none |
| L-14 | GitHub Actions minutes for CI | **Unknown to us** (public-repo allowance not checked) | n/a | GitHub | Unknown |

Not applicable: *compute time per function invocation*: the system is a long-running container, not a
function service. *Our own quotas or budgets*: none configured; there are no cost alerts because the plan is free.

## Q5.3 Behavior at each limit

"Expected" rows are conclusions from configuration, documentation or analysis. **None of these limits was
deliberately exercised by the team**, except L-06 which occurred naturally and L-04 which is routinely observed.

| ID | What happens at the boundary | Can it continue as configured? Charges? | User response, in-flight work, data, recovery | Evidence and limits of the evidence |
|---|---|---|---|---|
| L-01 | Render documents that free services stop when the hours are used up; **exact behavior not confirmed from the text we read** (check [R1]). Arithmetic: one always-on service uses 24 × 31 = 744 h in a 31-day month, so keeping one service awake leaves about 6 h for the other two. | Idle spin-down is what keeps three services under 750 h today. No overage charge is expected on a free instance (unverified). | Requests would fail or time out until the month resets. Data in Postgres is untouched. Recovery: wait, or upgrade. | *doc + analysis*; **not exercised** |
| L-02 | A process exceeding 512 MB is expected to be killed and restarted by the platform (unverified). Our service holds no large in-memory state; coverage tracing during `/test/*` sessions adds overhead (not measured). | Yes if memory stays low. Not measured. | In-flight requests fail with a 5xx or connection error; committed data is safe (Postgres transactions). A `startup` log event after an unexpected gap suggests a restart. | *analysis*; **not exercised**; peak memory never measured |
| L-03 | Requests slow down rather than fail. The performance test (AC-16: 95% of requests under 1 s with 100 incidents; `tests/test_ac14_ac16_auth_reset_perf.py`) passed locally and on the deployed service in earlier phases; that is the only load evidence we have. | Yes | Slow responses first; tester timeouts (L-12) are the first visible failure. | *measurement* (AC-16, small load) + *analysis*. No concurrent-user load test. |
| L-04 | The first request after idleness waits about a minute, then succeeds. Our tester wakes the target through `/health` first and allows up to 120 s for setup (`tester/main.py`). | Yes | A client with a short timeout will see a timeout once. No data effect. | *observed* in cross-team runs and documented in the README; duration is the documented "about a minute", not a controlled measurement |
| L-05 | Writes fail once storage is full; the service would return 500 `INTERNAL_ERROR` for writes and keep serving reads. Records are append-only, so storage only grows. | No (until rows are removed, which only `/reset` does) | Writes rejected; earlier data intact. Recovery: `/reset` (test data) or upgrade the plan. Real use at this scale (small text rows) is far below 1 GB: **estimate, not measured**. | *doc + analysis*; **not exercised** |
| L-06 | The database is deleted. The service then returns 503 on `/health` and 5xx on operations. | No | All data is lost; schema is recreated automatically when a new database is attached (runbook §4). **Happened 2026-11-17; recreated empty 2026-11-19.** Next expiry about 2026-12-19. | *observation* (the expiry) + README record |
| L-07 / L-08 | Our pool (max 5) is far below the server limit (100). When all 5 pool connections are busy, further requests wait for a connection; there is no `timeout=` on most `pool.connection()` calls, so psycopg-pool's default applies (30 s, **default not re-verified**). A request waiting that long would fail with a 5xx. Writes to the same incident are serialized by `SELECT … FOR UPDATE` and wait for the lock. | Yes at the expected load | Queueing under bursty load; no data loss. | *config + analysis*; **not exercised**; no concurrency test |
| L-09 | Files are lost at restart. | Yes: no file is used | None | *config* (no filesystem writes in `app/`; the log goes to stdout) |
| L-10, L-11, L-13, L-14 | **Unknown.** We have not determined values or behavior. | Unknown | Unknown | Not investigated. Reported as unknown, not as unlimited. |
| L-12 | Tester returns an error with source `communication` when a target does not respond in time. | Yes | The run is reported as an error, not a pass. | *config + tester self-tests* (`tester_tests`) |

## Conclusion and limits of this evidence

What we can support: the deployment sits on the smallest free tier, the dominant operational risks are idle
spin-down (L-04) and database expiry (L-06), and both have already been observed. What we cannot support:
any claim about behavior at memory, CPU, storage, connection-pool or monthly-hours exhaustion, because none was
tested. A reduced-limit experiment that would close the largest gap: run the contract suite with a pool
`max_size` of 1 against a local Postgres and with a container `--memory=128m`, and record the observed errors.
