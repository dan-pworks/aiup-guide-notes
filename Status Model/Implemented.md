# Status: Implemented

## Summary
All units of the use case specification have working code (main scenario, alternative/exception flows, business rules, and any NFR/constraint the UC must prove). Tests may not yet fully cover it.

## Who sets it
- **Set by:** a person, based on evidence (coverage audit may suggest it).
- **Meaning:** "the code exists for the specified behavior; verification is next."

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | UC is [[Approved]] (or consciously built); code implemented per [[../Artifacts/Stack File\|Stack File]] and ADRs. |
| **Exit → [[Tested]]** | Every spec unit has a passing test and the suite passes. |

## Evidence / artifacts
- Code/migrations implementing the UC (UC/BR IDs carried where rules are enforced).
- Coverage audit shows every spec unit has code.
- Build passes.

## Example
```markdown
# UC-002: Borrow book
- Status: Implemented
- Status date: 2026-05-14
- Evidence: coverage audit 2026-05-14 — code present for main flow, AF-1, AF-2, BR-002-1, BR-002-2; tests pending for AF-2.
```

## Template (status record / coverage snippet)
```markdown
- Status: Implemented
- Status date: YYYY-MM-DD
- Evidence: <coverage audit / build link>

| Spec unit | Code | Test | Notes |
|---|---|---|---|
| Main scenario | yes | yes | |
| AF-1 <name> | yes | pending | |
| BR-<NNN>-1 | yes | pending | |
```
