# Cybersecurity case (Phase 6, Q9)

Scope: the deployed system service, its Postgres database, and the Flask web frontend. The tester and CI are
covered only where they touch the key. Source state: commit `a41e37a` (2026-12-07). "Verified" means a named test
or a re-readable line of code; everything else is labeled **untested** or **gap**. No penetration test, fuzzing or
dynamic security scan was run.

## Q9.1 Threat model

### Data-flow diagram

```mermaid
flowchart LR
  U["Analyst (browser)"] -->|"HTTPS, session cookie"| FE["Web frontend (Flask, Render)"]
  C["API client / podmate tester"] -->|"HTTPS, X-API-Key"| API["System API (FastAPI, Render)"]
  FE -->|"HTTPS, X-API-Key (server side)"| API
  API -->|"SQL, DATABASE_URL"| DB[("Postgres: incidents, evidence, decisions, filings, events, users")]
  API -->|"JSON lines"| LOG["Render log stream"]
  T["Our tester service"] -->|"HTTPS, key from TARGETS"| API
  subgraph TB1["Trust boundary: Render platform, private to the team"]
    FE
    API
    DB
    LOG
    T
  end
```

The browser and API clients are outside the boundary; the key and `DATABASE_URL` live in Render environment
variables inside it.

### Assets, entry points, attackers

- **Assets:** the incident records and decision history (integrity matters most: they establish when the 8-K clock
  started), the API key, the database connection string, availability of the deadline status.
- **Entry points:** every API operation (key required except `/health`, `/openapi.yaml`, `/openapi/system-test-interface.yaml`,
  `/docs`), `/test/setup` and `/reset` (key required), the frontend pages and `/login`.
- **Attacker capabilities assumed:** anyone on the internet who knows the URLs; a podmate or grader who holds the
  shared key; a user of the frontend. **Not assumed:** compromise of Render, GitHub or Postgres itself.

### Threats and controls

| # | Threat | Asset / path | Security requirement | Control (state) | Why it works / assumption |
|---|---|---|---|---|---|
| T1 | Unauthenticated access to incident data | All operations | REQ-13 | Key checked in middleware before routing; constant-time `hmac.compare_digest` (`app/main.py`). **Verified**: AC-14 tests | Assumes the key stays secret |
| T2 | Eavesdropping on the key or data | Network | REQ-13 (HTTPS) | TLS terminated by Render; the frontend refuses a non-HTTPS API URL except localhost; session cookie `Secure` over HTTPS (`frontend/app.py`). **Verified**: `test_ac14_served_over_https` (only runs against an `https://` target) | Assumes Render's TLS |
| T3 | SQL injection through text fields | Database | REQ-02, REQ-14 | Parameterized queries via psycopg (`%s`); the only formatted SQL is `TRUNCATE` over a constant table list. Field validation and length caps (`app/validation.py`). **Verified**: validation tests (AC-02, AC-06); **no injection-specific test** | Assumes no string-built SQL is added |
| T4 | Tampering with or deleting records | Decision history | REQ-07 | Append-only triggers on incident-domain tables; 405 for edit/delete. **Verified**: `test_req07_*`. A holder of database credentials could still drop the triggers | Assumes `DATABASE_URL` is secret and only the app uses it |
| T5 | Wiping all data through the API | `/reset`, `/test/setup` | REQ-14 (course testing) | Key required. **Gap:** the same single key that reads data can erase it; the test endpoints exist in production | Needed by the course; a real product must remove or restrict them |
| T6 | Key disclosure through logs or errors | Logs | Confidentiality | Bodies and `X-API-Key` never logged; unexpected errors return a generic 500 with truncated detail in the log only. **Verified by code reading**; **no log-scanning test** | |
| T7 | Vulnerable dependency | Runtime packages | Supply chain | `pip-audit` on both requirement sets in CI (`.github/workflows/ci.yml`); starlette pinned for advisories (`requirements.txt`). **Verified in CI**; scope is known advisories at scan time only | |
| T8 | Open frontend: anyone with its URL can create incidents | Frontend | Authentication | CSRF protection on all forms; staged shared-password login, **disabled until `FRONTEND_PASSWORD_HASH` is set**. **Gap while unset**; no per-user identity (a `users` table is only a draft) | Do not treat the frontend as protected until the variable is set and checked |
| T9 | Key sharing across the pod | Shared key | Accountability | Documented rotation procedure (`docs/runbook.md` §4). **Gap:** one key means no attribution and no per-client revoke | |
| T10 | Denial of service | Availability | REQ-15 | None beyond the platform. **Gap:** no rate limiting; free-plan CPU is 0.1 | See `docs/resource-limits.md` |
| T11 | Running as root in the container | Host | Hardening | Dockerfile creates and uses `appuser`. **Verified by reading the Dockerfile** | |

## Q9.2 Evidence and residual risk

| Control | Method and scope | Result | Limitation |
|---|---|---|---|
| API key (T1) | Contract tests AC-14 in CI and against the deployed service | Passed in the phases where run (README, Phase 5: 190 passed / 1 skipped on the deployed run) | Tests one key, one service; no brute-force test |
| HTTPS (T2) | `test_ac14_served_over_https` | Skipped in CI by design (http), run against the deployed URL | Re-run against the current deploy before submission |
| Input handling (T3) | Validation tests, `mypy --strict`, code reading of `app/db.py` | Supports "no string-built SQL with user data" | No fuzzing or injection payload tests |
| Append-only (T4) | `test_req07_*`, trigger definitions in `app/schema.sql` | Supported | Not tested against a privileged DB user |
| Dependencies (T7) | `pip-audit` in CI | Passes when CI is green (**not re-run here**) | Known advisories only; the frontend requirements are not in the audit command |
| Frontend (T8) | Code review of `frontend/app.py` (CSRF, cookie flags, password hash check) | Controls present in code; **not enabled in production until the hash is set** | No test file for the login or CSRF behavior was found |

**Unresolved risks.** (1) T5/T9/T10: one shared key, destructive endpoints and no rate limit, so a leaked key
means total loss of data and availability; proposed treatment: per-client keys, remove `/reset` and the test
endpoints from a production build, rate limit at the proxy. (2) T8: open frontend until the hash is configured;
treat as unresolved until someone confirms the variable exists in Render. (3) Frontend dependencies are
outside `pip-audit`; add `frontend/requirements.txt` to the CI audit step.

**Conclusion.** Supported: authenticated, encrypted, append-only API with parameterized SQL and no secret
logging, for the threat model above. Not supported: protection against an attacker who holds the key, protection of
the frontend, resistance to load, or any claim from dynamic testing.
