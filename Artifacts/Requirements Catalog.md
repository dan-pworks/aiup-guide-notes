# Artifact: Requirements Catalog (`docs/requirements.md`)

> The agreed, traceable list of what the system must do and the qualities/limits it must respect.

## Purpose
Capture functional requirements, non-functional requirements (NFRs), and constraints with stable IDs so every use case, test, and decision traces back to an agreed need.

## When to create / update
- **Greenfield:** after the vision; drafted by the agent, reviewed/owned by the Requirements Engineer (RE).
- **Brownfield:** reverse-engineer from actual behavior, then correct with domain experts.
- **Update when:** a new/changed need is accepted. Never change meaning silently; new behavior = new/updated requirement with a status change.

## How to create
1. Derive Functional Requirements (*FRs*) from vision goals (one user-observable capability each). Write as user stories where it helps.
2. Capture Non-Functional Requirements (*NFRs*) — performance, security, usability, reliability, accessibility, maintainability, etc. — with measurable criteria.
3. Capture Constraints (*CON*s)  — tech, regulatory, integration, budget/time, mandated stack — constraints limit solutions, not features.
4. Assign stable IDs: `FR-*`, `NFR-*`, `CON-*`. Keep them immutable; deprecate rather than renumber.
5. Record assumptions and push unknowns to [[Open Questions]] (`OQ-*`) instead of guessing.
6. Link each *FR* to the use cases that realize it (filled as *UCs* are specified).

## Quality checks
- [ ] Every requirement has a unique ID, clear text, and a status.
- [ ] FRs are observable/testable; NFRs have measurable criteria.
- [ ] No implementation detail disguised as a requirement (unless a real constraint).
- [ ] Every FR maps to ≥1 use case; no orphan use cases.
- [ ] Consistent with vision goals and non-goals.

## Template
```markdown
# Requirements Catalog — <Product name>

## Status legend
Proposed | Accepted | Implemented | Verified | Deferred | Deprecated

## Functional requirements
| ID | Requirement (user story / capability) | Priority | Status | Use cases | Notes |
|---|---|---|---|---|---|
| FR-001 | As a <role>, I want <capability> so that <benefit>. | Must | Proposed | UC-001 | |
| FR-002 | ... | Should | Proposed | | |

## Non-functional requirements
| ID | Category | Requirement | Measure / acceptance criterion | Status |
|---|---|---|---|---|
| NFR-001 | Performance | <quality> | <e.g. p95 < 2s for X> | Proposed |
| NFR-002 | Security | <quality> | <criterion> | Proposed |

## Constraints
| ID | Constraint | Rationale | Status |
|---|---|---|---|
| CON-001 | <mandated limit/tech/rule> | <why> | Accepted |

## Assumptions
- A-1: <assumption> (confirm by <date/owner>)

## Open questions
- See [[Open Questions]] (OQ-*).
```
