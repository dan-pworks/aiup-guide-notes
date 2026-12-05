# Artifact: Acceptance Protocol (`docs/acceptance/<release-or-scope>.md`)

> The evidence that the business accepted the delivered behavior.

## Purpose
Record the outcome of user acceptance testing per test case: what was exercised, by whom, when, and whether it passed. It is the gate for marking use cases `Done`.

## When to create / update
- **Greenfield/Brownfield:** during Transition / UAT for a release or increment.
- **Update when:** a test case is executed or re-executed. Results are recorded as-is (no rewriting failures).

## How to create
1. Create one protocol per acceptance round/release (folder `docs/acceptance/`).
2. List the test cases in scope (`TC-*`) and the UCs they cover.
3. For each TC, record execution rows: date, tester, result (Pass/Fail/Blocked), and remarks/evidence.
4. On failure: log the issue, decide the fix (code or spec — a conscious choice), re-test, and record the new row.
5. When all rows for the UCs in scope pass and the owner confirms, mark those UCs `Done`.

## Quality checks
- [ ] Every in-scope TC has a recorded result with tester and date.
- [ ] Failures include evidence and a disposition (fix code / fix spec / defer).
- [ ] No UC marked `Done` without passing acceptance rows and owner confirmation.
- [ ] Protocol is versioned with the release/scope it covers.

## Template
```markdown
# Acceptance Protocol — <Release / scope / date>

- Scope: <release, iteration, or feature set>
- Date: YYYY-MM-DD
- Owner: <product owner / business lead>
- Build/version: <tag/commit>

## Summary
| Test case | Use cases | Result | Tester | Date | Remarks |
|---|---|---|---|---|---|
| TC-001 <name> | UC-001, UC-002 | Pass | <name> | YYYY-MM-DD | |
| TC-002 <name> | UC-003 | Fail | <name> | YYYY-MM-DD | <issue ref> |

## Details

### TC-001 — <name>
- Preconditions verified: yes/no
- Steps executed: all / partial (note)
- Result: Pass | Fail | Blocked
- Evidence: <link/screenshot/log>
- Issues: <id/description or none>

## Defects / decisions
| Issue | Related TC/UC | Disposition | Owner | Status |
|---|---|---|---|---|
| <bug/clarification> | TC-002 / UC-003 | Fix code / Fix spec / Defer | <name> | Open |

## Sign-off
- [ ] All in-scope acceptance rows passed.
- [ ] Product owner confirms acceptance.
- Decision: Accepted / Accepted with conditions / Rejected
- Signed by: <name, role, date>
```
