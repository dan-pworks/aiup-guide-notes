# Status: Reviewed

## Summary
The use case specification has been checked for consistency, completeness, and testability, and review findings have been fixed. It is ready for product-owner approval.

## Who sets it
- **Set by:** a person (Requirements Engineer / reviewer) after a clean spec review.
- **Meaning:** "the spec is coherent and unambiguous; business approval is next."

## Entry / exit
| | Criteria |
|---|---|
| **Entry** | UC is [[Draft]]; spec review done (IDs/refs resolve, no contradictions, failure paths covered, BRs testable, data matches model). |
| **Exit → [[Approved]]** | Product owner confirms the UC is in scope to build. |

## Evidence / artifacts
- Review findings resolved in `docs/use_cases/UC-*.md`.
- No blocking [[../Artifacts/Open Questions\|OQ]].
- Traceability holds (FR ↔ UC ↔ BR).

## Example
```markdown
# UC-002: Borrow book
- Status: Reviewed
- Primary actor: Member
- Requirements: FR-002, NFR-003
- Blocking OQs: none

## Review notes
- 2026-05-10: AF-1 added for overdue-loan case; BR-002-1 clarified (reviewer: A. Perez).
```

## Template (status block)
```markdown
- Status: Reviewed
- Status date: YYYY-MM-DD
- Reviewer: <name>
- Review outcome: clean / findings fixed
- Blocking OQs: none
```
