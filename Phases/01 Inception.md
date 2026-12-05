# Phase: Inception

> Agree on why we are building this, for whom, and what "in scope" means.

## Purpose
Establish a shared, justified direction. Inception reduces the risk of building the wrong thing by clarifying the problem, stakeholders, goals, boundaries, and the highest-value requirements. It ends with a go/no-go on a coherent scope — not with code.

## Entry criteria
- A business problem/opportunity and a sponsor/stakeholder.
- (Brownfield) access to the existing system, its users, and any current docs.

## Key activities
- Capture the problem, goals, target users/actors, and explicit non-goals.
- Draft the initial requirements catalog (functional + NFRs + constraints) and the glossary.
- Identify risks, assumptions, and unknowns; log unknowns as [[../Artifacts/Open Questions|Open Questions]] (OQ-*), not guesses.
- Sketch the initial use case scope (names/IDs) to confirm coverage of goals.
- Align stakeholders on scope and priorities (what's in the first increment).

## Artifacts produced / updated
| Artifact | Role in this phase | Required |
|---|---|---|
| [[../Artifacts/Vision\|Vision]] (`docs/vision.md`) | Problem, users, goals, non-goals, success measures. Source of truth. | Yes |
| [[../Artifacts/Requirements Catalog\|Requirements Catalog]] (`docs/requirements.md`) | Initial FR/NFR/constraints with IDs and priorities. | Yes |
| [[../Artifacts/Glossary\|Glossary]] (`docs/glossary.md`) | Shared domain terms. | Yes |
| [[../Artifacts/Open Questions\|Open Questions]] (`docs/open_questions.md`) | Assumptions/unknowns to resolve. | As needed |
| [[../Artifacts/Use Case Diagram\|Use Case Diagram]] (`docs/use_cases.puml`) | Optional early scope sketch (actors ↔ candidate UCs). | Optional |

## Workflow
```mermaid
flowchart TD
    A[Business need / idea] --> B[Identify stakeholders & actors]
    B --> C[Write Vision: problem, goals, non-goals]
    C --> D[Draft Requirements Catalog & Glossary]
    D --> E{Unknowns?}
    E -- yes --> F[Log OQ-* in Open Questions]
    F --> G[Stakeholder review & prioritize]
    E -- no --> G
    G --> H{Scope agreed?}
    H -- no, re-scope --> C
    H -- yes --> I[Baseline for Elaboration]
```

## Exit criteria (gate)
- [ ] Vision is written and agreed (goals + explicit non-goals).
- [ ] Initial requirements catalog has IDs, priorities, and NFRs/constraints.
- [ ] Glossary covers core domain terms.
- [ ] Open questions are recorded with owners; blocking ones scheduled.
- [ ] Stakeholders agree on the scope of the first increment (go/no-go).

## Common pitfalls
- Writing solutions instead of needs; skipping non-goals.
- Guessing answers instead of recording OQ-*.
- A "complete" spec — Inception is deliberately lightweight; detail comes next. 

**Next:** [[02 Elaboration]] locks down the domain model and architecture baseline.