# Phase 6 index: release, requirements, gaps, artifacts, compliance

Draft prepared 2026-12-09 from the repository at `main` = `a41e37a` (2026-12-07). Items in **[TEAM]** need a human
to fill in from a run or a decision; they were not invented here. Requirement and AC IDs are those of the
shared specification (`openapi/contract.yaml`, README "Status by requirement").

## 1. Final release and specification version (Q1.1)

- **Release:** the commit that is deployed on `https://incident-clock.onrender.com` and returned in the
  `X-Service-Version` header. **[TEAM]** record the 12-character value and the date you read it. The last value
  recorded in earlier docs is `f412b600a01d` (2026-11-22); `main` has moved since (list operation, frontend
  screens, sign-in groundwork), so the deployed commit may differ.
- **Specification:** pod contract **v1.0**, with one team-side extension: `GET /incidents` (summaries + `count`),
  not yet agreed by the pod (ISSUE-01). The `version:` field in `openapi/contract.yaml` still reads `1.0.0`.
  **[TEAM]** decide whether to call it v1.1 and tell the podmates.

## 2. Requirement status (Q1.1)

Status as stated in the README at Phase 5; re-check before submission. Evidence names are test files in `tests/`
and `unit_tests/`.

| Requirement | Status | Validation reference |
|---|---|---|
| REQ-01 Create incident | delivered | AC-01, `test_ac01_*` |
| REQ-02 Reject invalid incident | delivered; count check depends on the unagreed `GET /incidents` | AC-02, `test_ac02_*` (count test still skipped) |
| REQ-03 Add evidence | delivered | AC-04, AC-05 |
| REQ-04 Record human decision | delivered | AC-06, AC-07 |
| REQ-05 Reject invalid decision | delivered | AC-06 |
| REQ-06 Corrections | delivered (interim interpretations ISSUE-24..26) | AC-08, `test_req06_*` |
| REQ-07 No edits/deletes | delivered; history readable only through the timeline (ISSUE-10) | `test_req07_*`, `test_ac08_*` |
| REQ-08 State rules (409) | delivered | AC-15, `test_ac15_*`, `test_req08_*` |
| REQ-09 Deadline calculation | delivered; supported range 2023-01-01..2027-12-20 | AC-09, AC-10, `unit_tests/` |
| REQ-10 Deadline status | delivered | AC-07, AC-11 |
| REQ-11 Record filing and timeliness | delivered | AC-11, AC-15 |
| REQ-12 Timeline, evidence summary | delivered (interim ISSUE-25) | AC-12, AC-13, `test_req12_*` |
| REQ-13 API-key auth, HTTPS | delivered | AC-14 (HTTPS test only runs against an `https://` target) |
| REQ-14 Error format, reset, RFC 3339/UTC | delivered | AC-01..07, AC-09..11, AC-15, AC-16 |
| REQ-15 Persistence, latency | delivered locally; deployed latency passed; **deployed restart check was pending** | AC-16, `scripts/persistence_check.py` |

**Run evidence for the final release [TEAM]:** release, environment, date, command, and passed/failed/skipped
counts. Last recorded run (Phase 5, deployed `f412b600a01d`): 191 tests, 190 passed, 1 skipped. Podmate-style
runs use the 166 non-provisional tests. These counts predate the commits after 2026-11-22.

## 3. Scope, deviations and known gaps (Q1.2)

| Gap | Requirement / workflow | User impact | Workaround or remaining work |
|---|---|---|---|
| Unagreed `GET /incidents` extension | REQ-02, AC-02, AC-16 | Podmates' services may lack it, so count checks fail or skip there | Agree it in the pod and bump the contract version, or keep the checks marked provisional |
| AC-02 count test is an unconditional skip | AC-02 | A regression in "rejected request creates nothing" would not be caught | Replace the skip with a before/after count assertion via `GET /incidents` (not done here; could not run the suite) |
| No amendment (8-K/A) or national-security-delay workflow | Compliance map §6 | The user must handle these outside the tool | Out of scope for the pod contract; document in the compliance section |
| Frontend open until `FRONTEND_PASSWORD_HASH` is set; no per-user accounts | Security T8 | Anyone with the URL can create incidents | Set the variable in Render, confirm `/login` works; finish the `users` schema |
| Deadlines supported only to 2027-12-20 | REQ-09 | Later determinations are unsupported | Extend the holiday fixture and its unit-test cross-check |
| Free database expires monthly (next about 2026-12-19) | REQ-15 | Data loss | See `docs/runbook.md` §4 and `docs/reliability.md` Q7.3 |
| Cross-team divergences: Saturday filing after a Friday deadline (we count 1 business day late, Team 11 expects 0), NOT_APPLICABLE after filing and `as_of` semantics (proposed for v1.1, ISSUE-22), timeline day-count unit, error-priority order | REQ-10, REQ-12, REQ-14 | Cross-team test results differ from ours | ISSUE-19, 22, 25 in `docs/spec-issues.md`; pod decision needed |
| Phase 5 entry missing from `docs/genai-log.md` | GenAI record | Incomplete disclosure | Added in this change set (§7) |

Scope changes since Phase 2 reported to the course: **[TEAM]** list them, or state none.

## 4. Artifact index (Q2.1, Q2.2)

| Artifact | Location | Purpose |
|---|---|---|
| Interface contract | `openapi/contract.yaml` | The 10 core operations plus the extension above |
| Test-interface specs | `openapi/system-test-interface.yaml`, `openapi/tester.yaml` | Course `/test/*` interface |
| Models A1, T1, M1–M4 | `docs/models.md` (Mermaid source); `docs/diagrams/*.png` | Architecture, test session, status, information, deadline, check order |
| Design requirements | `docs/design-requirements.md` | DR-01..DR-25 mapped to tests (model coverage) |
| Spec issues | `docs/spec-issues.md` | ISSUE-01..26, interim interpretations |
| Runbook | `docs/runbook.md` | Deploy, health, metrics, recovery, debt |
| Resource limits | `docs/resource-limits.md` | Limit inventory and behavior |
| Reliability | `docs/reliability.md` | FMEA, fault tree, decision |
| Security | `docs/security.md` | Data-flow diagram, threats, evidence |
| GenAI log | `docs/genai-log.md` | Disclosure and corrections |

**Known mismatch to report in Q2.1:** `docs/diagrams/*.png` were last regenerated 2026-11-01 (a1–m4) and
2026-10-30 (t1), while `docs/models.md` was updated in Phase 5, so the images may not match the Mermaid source.
Either regenerate them or state this mismatch. **[TEAM]** Architecture model A1 should also be checked for the
frontend, the list operation and the draft `users` tables, which are newer than the images.

## 5. Static and regression validation (Q4.3, Q4.4)

CI (`.github/workflows/ci.yml`) runs ruff lint and format, `mypy` (strict), `openapi-spec-validator` on the three
OpenAPI files, `pip-audit` on `requirements.txt` and `requirements-tester.txt`, tester self-tests, deadline unit
tests, then the contract suite, persistence check, system `/test/*` checks and two tester end-to-end runs.
**[TEAM]** paste the result of the latest green `ci` run on `main` as the final-release evidence. Not covered:
`pip-audit` does not include `frontend/requirements.txt`. The regression suite is the whole `tests/` directory
(every phase's ACs run on every build); a regression would show as a failure there.

## 6. Regulatory compliance map (Q8.1)

Provisions: Form 8-K Item 1.05 and General Instruction B.1 (17 CFR 249.308); Item 1.05(c) delay on written
Attorney General determination; Instructions to Item 1.05 on timing of the materiality determination and amendment.
**[TEAM]** align the "Phase 1 obligation" column with the IDs in your Phase 1 report; they are not in this repository.

| Obligation (provision) | Requirement | Control in the system | Evidence | Status |
|---|---|---|---|---|
| Disclose within four business days after the materiality determination (Gen. Instr. B.1; Item 1.05(a)) | REQ-09, REQ-10 | Deadline computed once from the Eastern Time date of `determinedAt`, skipping weekends and federal holidays; status PENDING/OVERDUE | AC-09, AC-10, AC-11, `unit_tests/` (holiday list cross-checked against 5 U.S.C. 6103, 2023–2027) | Supported within 2023-01-01..2027-12-20; our Saturday-case reading differs from Team 11's (open) |
| Materiality is determined by the registrant | REQ-04, REQ-05 | The system never decides materiality; a human records the decision with rationale and cited evidence | AC-06, AC-07 | Supported (by design) |
| Determine materiality without unreasonable delay after discovery (Instruction to Item 1.05) | REQ-12 | Records `discoveredAt` and `determinedAt`; the timeline reports the interval (Eastern Time calendar days, ISSUE-25) | AC-12, AC-13 | **Partial:** it measures the interval but does not judge whether it was reasonable |
| Keep an accurate, tamper-resistant record of what was decided and when | REQ-06, REQ-07 | Append-only tables; corrections are new decisions with history kept | AC-08, `test_req07_*`, trigger definitions | Supported; no per-user identity (shared key), see `docs/security.md` |
| Record the filing and whether it was timely | REQ-11 | Filing stored with accession number, timeliness vs the stored deadline | AC-11, AC-15 | Supported |
| Amend the 8-K when information was not determined at filing (Instruction to Item 1.05) | none | A second filing is rejected with 409 (state FILED) | none | **Unresolved:** no amendment workflow |
| Delay filing on a written Attorney General determination (Item 1.05(c)) | none | None | none | **Unresolved:** not modeled; the clock would keep running and show OVERDUE |

**Consequence of the gaps:** the tool computes and records, but a registrant needing an amendment or a
national-security delay must manage those outside it, and a wrong `determinedAt` yields a confidently wrong
deadline (`docs/reliability.md` F5). Legal interpretation of the provisions was not reviewed by a lawyer.

## 7. GenAI use (Q10.1)

See `docs/genai-log.md`. For this Phase 6 documentation pass: a Claude (Anthropic) coding agent read the repository
and drafted `docs/runbook.md`, `docs/resource-limits.md`, `docs/reliability.md`, `docs/security.md` and this file,
at a team member's request. It could not install packages or run the test suite, so no new test or static-check
result was produced; the contents come from reading the code and from Render documentation seen through a search
tool. A team member must read every claim, in particular the **[TEAM]** items and the Render limit values.
