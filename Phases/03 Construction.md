# Phase: Construction

> Build working, tested use cases — one vertical slice at a time, spec first.

## Purpose
Deliver the product incrementally. For each use case, the specification drives implementation and tests, and a coverage audit proves they match. Construction repeats per use case inside short iterations (each iteration still touches all phases as needed).

## Entry criteria
- Elaboration baseline: stable [[../Artifacts/Entity Model|Entity Model]], [[../Artifacts/Use Case Diagram|Use Case Diagram]], [[../Artifacts/Stack File|Stack File]]/ADRs, and reviewed UC specs for the increment.
- Selected UC is `Reviewed`/`Approved` with no blocking [[../Artifacts/Open Questions|Open Questions]].

## Key activities
- Pick the next UC (unblocks others, few preconditions, visible value).
- Specify/review the UC (behavior, flows, BR-*, postconditions) — spec before code.
- Implement bottom-up by layer per the stack file (schema → persistence → domain/service → API/UI), within architecture/ADRs.
- Test against the spec (main scenario, alternative flows, each BR allowed/rejected, postconditions) at the right integration layer; keep tests repeatable.
- Audit coverage (spec ↔ code ↔ tests) and report gaps; fix gaps, don't relax the spec.
- Demo to stakeholders; feed changes back as spec updates. Handle new features/changes/bugs as spec changes (reconcile, don't regenerate).

## Artifacts produced / updated
| Artifact | Role in this phase | Required |
|---|---|---|
| [[../Artifacts/Use Case Specification\|Use Case Specification]] (`docs/use_cases/UC-*.md`) | Source of truth for the slice; updated first on any change. | Yes (per UC) |
| Code & migrations (per [[../Artifacts/Stack File\|Stack File]]) | Implementation of the UC, carrying UC/BR IDs. | Yes |
| Automated tests (per [[../Artifacts/Stack File\|Stack File]]) | Spec-based verification; repeatable test data. | Yes |
| [[../Artifacts/Test Case\|Test Case]] (`docs/test_cases/TC-*.md`) | End-to-end journeys chaining UCs (when flows span UCs). | When applicable |
| [[../Artifacts/Open Questions\|Open Questions]] (`docs/open_questions.md`) | Gaps discovered during build/test. | As needed |
| [[../Artifacts/Requirements Catalog\|Requirements Catalog]] / [[../Artifacts/Entity Model\|Entity Model]] / ADRs | Updated when the change truly affects them. | As needed |

## Workflow (per use case)
```mermaid
flowchart TD
    A[Pick next UC] --> B[Specify / refine UC spec]
    B --> C{Blocking OQ?}
    C -- yes --> D[Resolve OQ with owner]
    D --> B
    C -- no --> E[Spec review -> Approved]
    E --> F[Implement bottom-up by layers]
    F --> G[Test against spec: scenarios, flows, BRs]
    G --> H[Coverage audit: spec vs code vs tests]
    H --> I{Gaps?}
    I -- yes --> J[Fix spec/impl/tests - do not relax spec]
    J --> F
    I -- no --> K[Demo & stakeholder review]
    K --> L{Change requested?}
    L -- yes --> B
    L -- no --> M[UC Tested / ready for acceptance]
    M --> N{More UCs in iteration?}
    N -- yes --> A
    N -- no --> O[Iteration increment]
```

## Exit criteria (gate, per increment)
- [ ] In-scope UCs implemented and tested; coverage audit shows no gaps.
- [ ] Tests pass (unit/integration/E2E as defined in the stack file).
- [ ] Spec, code, and tests are in sync; UC/BR traceability holds.
- [ ] Stakeholder demo completed; feedback captured as spec updates/OQs.
- [ ] No unresolved blocking OQs for delivered UCs.

## Common pitfalls
- Coding before the spec is reviewed/approved (guessing behavior).
- Flipping status without evidence; skipping the coverage audit.
- Regenerating working code instead of reconciling changes in place.
- Testing only the happy path (missed alternative flows/BRs). 

**Next:** [[04 Transition]] hardens, accepts, and hands the increment over.