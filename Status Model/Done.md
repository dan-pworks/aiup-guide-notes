# Status: Done

## Summary
The use case has been accepted by the business. Its specified behavior is implemented, tested, and confirmed in acceptance — the UAT evidence exists.

## Who sets it
- **Set by:** on acceptance confirmation (product owner / business lead), after all acceptance rows for the UC pass.
- **Meaning:** "the business accepts this behavior as delivered."

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | UC is [[Tested]]; acceptance executed and recorded. |
| **Exit** | Terminal for the delivered scope. A future change reopens work as a spec change (status moves back through the cycle for the affected UC). |

## Evidence / artifacts
- [[../Artifacts/Acceptance Protocol\|Acceptance Protocol]] with passing rows, tester, and date.
- Owner sign-off recorded.
- Linked requirements status updated as appropriate.

## Example
```markdown
# UC-002: Borrow book
- Status: Done
- Status date: 2026-05-20
- Evidence: Acceptance Protocol 2026-05-20, TC-003 pass (tester: M. Lee); signed off by Dana (PO).
```

## Template (status block)
```markdown
- Status: Done
- Status date: YYYY-MM-DD
- Accepted in: <Acceptance Protocol link/name>
- Tester: <name>
- Signed off by: <name/role>
- Notes: <conditions or none>
```
