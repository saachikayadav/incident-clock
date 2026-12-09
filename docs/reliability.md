# Reliability: FMEA and fault tree (Phase 6, Q7)

Models: architecture `A1` and test-session `T1` in `docs/models.md`; deployment in `render.yaml`.
Source state: commit `a41e37a`. Ratings are qualitative judgments, not measurements; uncertainty is stated.

## Q7.1 FMEA

**Boundary.** Included: the system service (FastAPI), its Postgres database, Render hosting and the API-key check,
because they sit on every core workflow (create incident, record decision, deadline status, filing). Excluded:
the tester and the web frontend (they are not part of the pod contract and a failure there does not stop the
API), GitHub/CI (build time, not run time), and the user's own network. The tester is covered by `tester_tests`.

| # | Component / dependency | Failure mode | System / user effect | Detection | Existing or proposed mitigation | Sev | Occ | Det |
|---|---|---|---|---|---|---|---|---|
| F1 | Render free web service | Idle spin-down, then ~1 min cold start | First request after 15 idle minutes is far over 1 s, or the client times out; an approaching 8-K deadline could be checked late | Visible only as one slow request in the logs; no alert | Existing: tester wakes the target through `/health`. Proposed: paid always-on plan, or a keep-alive (see Q7.3) | Medium | High (every idle gap) | Low |
| F2 | Free Postgres | Expires after 30 days (happened 2026-11-17) | All data lost; operations return 5xx; `/health` returns 503 | `/health` 503; `unhandled_exception` events | Existing: schema recreated at startup, runbook §4. Proposed: paid plan with backups | High | High (monthly, certain) | Medium |
| F3 | Database connection | Database unreachable or pool exhausted | 5xx on every operation; requests queue up to the pool wait | `/health` 503; slow `latency_ms` | Existing: pool of 5, `ping` with 5 s timeout. Proposed: explicit pool and statement timeouts, alert on `/health` | High | Low–Medium | Medium |
| F4 | `deadline.py` + `fixtures/holidays.json` | Determination date outside 2023-01-01..2027-12-20, or a wrong holiday entry | Wrong or unsupported deadline, shown as correct | Unit tests cross-check the list against 5 U.S.C. 6103 for 2023–2027; nothing detects dates beyond the range at run time | Existing: unit tests and mutation checks (genai-log C14). Proposed: reject or warn for dates outside the supported range | High (legal) | Low now, rising after 2027 | Low outside the range |
| F5 | Human input (determination time) | Wrong `determinedAt` entered | A confidently wrong deadline; the system cannot know | None automatic; the timeline and corrections allow a fix after the fact | Existing: corrections are new decisions; history is kept (REQ-06/07). Process control belongs to the user | High | Medium (judgment) | Low |
| F6 | Concurrent writes to one incident | Two decisions or a decision and a filing race | Without locking: two "current" decisions or a state contradiction | Contract tests for 409 rules | Existing: `SELECT … FOR UPDATE` row lock before the state check (`app/db.py`) | High | Low (mitigated) | Medium |
| F7 | API-key check | Key leaked or lost | Unauthorized full access, or all clients get 401 | `UNAUTHORIZED` counts in logs | Existing: constant-time compare, never logged; rotation in the runbook. Proposed: per-user credentials | High | Low–Medium | Low |

**Priorities.** F2 (certain, recurring, destroys the audit trail), F1 (most frequent user-visible failure), then
F5 and F4 (rare but they silently produce the wrong legal answer). Uncertainty: occurrence for F3 and F7 is
guessed; we have no incident history for them. Detectability is low for F1, F4 and F5 because there is no
alerting and no run-time range check.

## Q7.2 Fault tree

**Representative request.** `GET /incidents/{incidentId}/deadline-status` for a material incident, with a valid key,
returning `200` with the status body (the operation a user relies on as a deadline approaches).
**Successful completion:** HTTP 200 with a correct body.

**Top event and N.** "The system cannot produce a successful response within **1 s**." N = 1 s comes from AC-16
("95% of requests under 1 s with 100 incidents"); AC-16 is a 95th-percentile target, so this top event is a
per-request outcome, not a violation of the requirement.

```mermaid
flowchart TD
  TOP["TOP: no successful response within 1 s"]
  TOP --> G1{{"OR"}}
  G1 --> A["A. Service not serving"]
  G1 --> B["B. Request rejected"]
  G1 --> C["C. Database step fails or is slow"]
  G1 --> D["D. Slow because of the host"]
  A --> GA{{"OR"}}
  GA --> A1["Spun down: first request waits about 1 min"]
  GA --> A2["Crash or OOM restart (512 MB)"]
  GA --> A3["Instance hours used up (750 h/month)"]
  B --> GB{{"OR"}}
  GB --> B1["Wrong or missing key (401)"]
  GB --> B2["Unknown incident ID (404)"]
  C --> GC{{"OR"}}
  GC --> C1["Database expired or deleted (30 days)"]
  GC --> GC2{{"AND"}}
  GC2 --> C2["All 5 pool connections busy"]
  GC2 --> C3["Waiting for a free connection or lock longer than 1 s"]
  GC --> C4["Database unreachable (network or maintenance)"]
  D --> D1["0.1 CPU shared: burst of requests"]
```

**Assumptions.** (1) Spin-down (A1) is not recovered inside 1 s: there is no keep-alive. (2) A1 and A3 share a
dependency: the same free-plan hours pool covers all three services, so keeping one service awake consumes hours
the others need (744 h in a 31-day month leaves about 6 h of the 750). (3) C1 is certain once every 30 days unless
someone re-creates the database; recovery is manual, so it is a long outage, not a blip. (4) Pool exhaustion
needs concurrent load beyond expected use (AND with a wait over 1 s); we never tested it. (5) B1 and B2 are
correct behavior for bad input, listed because the top event is defined from the client's point of view; they
are excluded from the reliability decision below.

## Q7.3 Reliability decision

**Failure path.** A1 (idle spin-down) and C1 (database expiry) are the two inadequately controlled paths, each a
single point of failure with no automatic recovery. This section addresses **C1**, whose effect is the worst:
FMEA F2 (loss of every record, which for a disclosure tool is the evidence of when the deadline started).

**Mitigation.** Move the system's database to a paid plan with backups, or schedule a daily `pg_dump` to a
location outside Render plus a calendar reminder 7 days before expiry. Mechanism: a paid instance does not
expire and backups bound the loss to the interval. Assumptions: the team has a budget or a place to store dumps.
Tradeoffs: a recurring cost versus a manual routine that people forget; neither fixes A1, which needs an
always-on paid web service (a free keep-alive would burn the monthly hours, assumption 2).

**Status and validation.** **Not implemented.** Evidence that would show it works: a restore test (dump, drop the
database, restore, then run the contract suite and `scripts/persistence_check.py`) and a recorded date after
the next expiry on which data is still present. Until then the mitigation is a proposal and **untested**.
