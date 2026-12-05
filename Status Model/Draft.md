# Status: Draft

## Summary
The use case specification has been written but not yet reviewed. It captures the intended behavior (actors, flows, rules) and may still contain gaps or open questions.

## Who sets it
- **Set by:** the author (human or agent) when the UC spec is created.
- **Meaning:** "this is proposed behavior, not validated yet."

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | A UC is identified (ID, name, actor, goal) and the spec is created. |
| **Exit → [[Reviewed]]** | Spec review completed and findings fixed; no blocking [[../Artifacts/Open Questions\|OQ]]. |

## Evidence / artifacts
- `docs/use_cases/UC-*.md` exists with status `Draft`.
- Linked FR/NFR/CON IDs filled in.
- Open questions logged as OQ-* (not guessed).

## Example
```markdown
# UC-002: Borrow book
- Status: Draft
- Primary actor: Member
- Requirements: FR-002
- Trigger: Member chooses to borrow an available book

## Open questions
- OQ-014: What is the maximum number of active loans per member? (blocking)
```

## Template (status block)
```markdown
- Status: Draft
- Status date: YYYY-MM-DD
- Author: <name/agent>
- Reviewers: <pending>
- Blocking OQs: <OQ-* or none>
```
