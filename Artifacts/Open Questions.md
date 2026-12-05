# Artifact: Open Questions (`docs/open_questions.md`)

> The parking lot for ambiguity. Gaps are recorded here — never guessed in code.

## Purpose
Track questions the specs cannot answer yet, so ambiguity is explicit, owned, and resolved before it turns into wrong code. A blocking question stops the affected use case.

## When to create / update
- **Greenfield/Brownfield:** any time a gap is found (during requirements, spec review, implementation, testing).
- **Update when:** an answer is agreed, a question is withdrawn, or new ambiguity appears.
- **Rule:** if you're tempted to guess, write an OQ instead.

## How to create
1. Add an entry with a stable ID (`OQ-001`), the context (UC/FR/section), and a precise question.
2. Mark whether it **blocks** progress and who should answer.
3. When answered, record the decision and the date/owner; then update the affected spec(s) to reflect the answer.
4. Close or withdraw with a reason; keep the record (don't delete history).

## Quality checks
- [ ] Question is specific and answerable (not vague).
- [ ] Linked to the exact UC/FR/step it affects.
- [ ] Blocking status is honest; blocked UCs are not implemented.
- [ ] Resolved questions are reflected back into the spec.

## Template
```markdown
# Open Questions — <Product name>

## Status legend
Open | Answered | Applied | Withdrawn

## Questions
| ID | Status | Blocks | Related to | Question | Answer / decision | Owner | Date |
|---|---|---|---|---|---|---|---|
| OQ-001 | Open | yes | UC-001 step 2 | <precise question> | | <role/name> | YYYY-MM-DD |
| OQ-002 | Answered | no | FR-003 | <question> | <decision> | <role> | YYYY-MM-DD |

## Log (optional detail)
### OQ-001 — <short title>
- Context: <where the gap was found>
- Options considered: <A / B>
- Decision: <chosen answer>
- Applied to: <spec files updated>
```
