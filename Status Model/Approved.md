# Status: Approved

## Summary
The product owner has agreed the use case is correct and in scope to build. This is a business decision, not an automated step.

## Who sets it
- **Set by:** the product owner (or delegated business authority).
- **Meaning:** "build this behavior as specified." Building an unapproved UC is a conscious risk, not the default.

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | UC is [[Reviewed]]; no blocking [[../Artifacts/Open Questions\|OQ]]; priority/scope confirmed. |
| **Exit → [[Implemented]]** | All spec units (scenarios, flows, BRs, required NFRs) have code, evidenced by a coverage audit. |

## Evidence / artifacts
- Approval recorded in the UC spec (or work tracker).
- UC is part of the agreed iteration/release scope.

## Example
```markdown
# UC-002: Borrow book
- Status: Approved
- Status date: 2026-05-11
- Approved by: Dana (Product Owner)
- Scope: Iteration 1 / Release 0.1
```

## Template (status block)
```markdown
- Status: Approved
- Status date: YYYY-MM-DD
- Approved by: <name/role>
- Scope: <iteration/release>
- Notes: <any condition or none>
```
