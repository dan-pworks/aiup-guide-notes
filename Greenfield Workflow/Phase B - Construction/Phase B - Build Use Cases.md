# Greenfield — Phase B: Construction (Build Use Cases)

> Repeat per use case. Outcome: working, tested use cases that match the spec.

This phase applies [03 Construction](../../Phases/03%20Construction.md) use case by use case. The [Use Case](../../Unit%20Case/Use%20Case.md) is the unit of delivery.

## Goal
Deliver value incrementally: for each UC, **spec → implement → test → audit → demo**, keeping spec/code/tests in sync.

## Workflow (per use case)

```mermaid
flowchart TD
    P[Pick next UC] --> S[7. Specify UC]
    S --> Q{Blocking OQ?}
    Q -- yes --> R[Resolve OQ with owner]
    R --> S
    Q -- no --> RV[8. Review & approve spec]
    RV --> I[9. Implement bottom-up by layers]
    I --> T[10. Test against spec]
    T --> C[11. Coverage audit]
    C --> G{Gaps?}
    G -- yes --> F[Fix spec/impl/tests]
    F --> I
    G -- no --> D[12. Demo & stakeholder review]
    D --> CH{Change requested?}
    CH -- yes --> S
    CH -- no --> N{More UCs?}
    N -- yes --> P
    N -- no --> INC([Increment ready for Transition])
```

## Steps

| # | Step | What to do | Artifact(s) | Status / gate |
|---|---|---|---|---|
| 7 | Specify the UC | Write actors, trigger, pre/postconditions, main scenario, alternative flows, BRs. Be concrete/observable. Log ambiguities as OQ-*. | [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md) (`docs/use_cases/UC-*.md`), [Open Questions](../../Artifacts/Open%20Questions.md) | [Draft](../../Status%20Model/Draft.md) |
| 8 | Review the spec | Spec review (refs, consistency, testability, failure paths). Fix findings; product owner approves. | [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md), [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md), [Entity Model](../../Artifacts/Entity%20Model.md) | [Reviewed](../../Status%20Model/Reviewed.md) → [Approved](../../Status%20Model/Approved.md) |
| 9 | Implement | Read spec + requirements + model + stack. Build bottom-up per [Stack File](../../Artifacts/Stack%20File.md) (schema → persistence → domain/service → API/UI). Respect ADRs; carry UC/BR IDs. | Code/migrations per [Stack File](../../Artifacts/Stack%20File.md), [Architecture Decision Record](../../Artifacts/Architecture%20Decision%20Record.md) | [Implemented](../../Status%20Model/Implemented.md) (evidence-based) |
| 10 | Test | Tests from the spec: main scenario, each alt flow, each BR (allow/reject), postconditions. Integration layer per stack; repeatable data. | Tests per [Stack File](../../Artifacts/Stack%20File.md) | [Tested](../../Status%20Model/Tested.md) (evidence-based) |
| 11 | Coverage audit | Matrix: scenario/flow/BR/pre/post vs code vs tests. Report gaps; fix, don't relax spec. | Audit (spec ↔ code ↔ tests) | Read-only evidence |
| 12 | Demo & review | Validate with stakeholder against spec. Feed changes back as spec updates (return to step 7/9). | [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md), [Open Questions](../../Artifacts/Open%20Questions.md) | Feedback loop |

## Construction rules
- **Spec first.** Change the spec before code; reconcile code/tests to the spec.
- **Bottom-up layers.** Follow [Stack File](../../Artifacts/Stack%20File.md); only touch layers the UC needs.
- **No status by guess.** Status moves on evidence (see [Status Model](../../Status%20Model/Done.md) notes).
- **Small vertical slices.** Pick UCs with few preconditions that deliver visible value.

## Per-UC evidence checklist
- [ ] Spec [Reviewed](../../Status%20Model/Reviewed.md)/[Approved](../../Status%20Model/Approved.md), no blocking OQ.
- [ ] Code covers every flow/BR (per [Use Case](../../Unit%20Case/Use%20Case.md)).
- [ ] Tests cover every flow/BR and pass.
- [ ] Coverage audit clean; traceability holds.

**Next:** [Phase C - Release and Handover](../Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md).
