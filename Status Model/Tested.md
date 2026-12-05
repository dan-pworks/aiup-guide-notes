# Status: Tested

## Summary
All units of the use case specification have automated tests and the relevant suite passes. The behavior is verified against the spec, but not yet business-accepted.

## Who sets it
- **Set by:** a person, based on evidence (coverage audit may suggest it).
- **Meaning:** "the specified behavior is verified by passing tests; acceptance is next."

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | UC is [[Implemented]]; tests cover main scenario, every alternative/exception flow, and every BR (allowed + rejected) plus postconditions. |
| **Exit → [[Done]]** | Business acceptance passes and owner confirms (see [[../Artifacts/Acceptance Protocol\|Acceptance Protocol]]). |

## Evidence / artifacts
- Passing test run (unit/integration/E2E as defined in the [[../Artifacts/Stack File\|Stack File]]).
- Coverage audit shows every spec unit has code + test.
- Repeatable test data.

## Example
```markdown
# UC-002: Borrow book
- Status: Tested
- Status date: 2026-05-15
- Evidence: CI run #482 passed; coverage audit clean (main, AF-1, AF-2, BR-002-1, BR-002-2, POST-S-1, POST-F-1).
```

## Template (status record / coverage snippet)
```markdown
- Status: Tested
- Status date: YYYY-MM-DD
- Evidence: <test run / CI link>

| Spec unit | Code | Test | Result |
|---|---|---|---|
| Main scenario | yes | yes | pass |
| AF-1 <name> | yes | yes | pass |
| BR-<NNN>-1 (allow/reject) | yes | yes | pass |
| POST-S-1 / POST-F-1 | yes | yes | pass |
```
