# Brownfield — Phase B: Spec-First Evolution

> Change existing behavior safely: update the spec, then reconcile code and tests.

This phase applies [03 Construction](../../Phases/03%20Construction.md) to an existing system. The key rule is **reconcile, don't regenerate**.

## Goal
Evolve the system through spec changes while preserving working behavior and keeping spec/code/tests aligned.

## Workflow

```mermaid
flowchart TD
    A[Change request: feature / change / bug] --> B[Classify intent]
    B --> C[Update spec first]
    C --> D{Blocking OQ?}
    D -- yes --> E[Resolve OQ]
    E --> C
    D -- no --> F[Implement: reconcile existing code]
    F --> G[Test: update/add/delete per spec]
    G --> H[Coverage audit]
    H --> I{Gaps?}
    I -- yes --> F
    I -- no --> J[Review / demo]
    J --> K([Ready for Transition])
```

## Steps

| # | Step | What to do | Artifact(s) | Key links |
|---|---|---|---|---|
| 1 | Inventory/slice (if new area) | Confirm the affected module/entry points and baseline specs exist. | [Phase A baseline](../Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md) | Don't change undocumented areas blindly. |
| 2 | Classify the change | Enhancement (new/changed behavior) vs Bug (spec/code disagree). | Work item + [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md) | See "Handling change" in main guide. |
| 3 | Update the spec first | Change the [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md); update [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md)/[Glossary](../../Artifacts/Glossary.md)/[Entity Model](../../Artifacts/Entity%20Model.md) if needed. Log gaps as [Open Questions](../../Artifacts/Open%20Questions.md). | UC spec + impacted artifacts | Spec before code. |
| 4 | Implement (reconcile) | Change existing code in place per [Stack File](../../Artifacts/Stack%20File.md) and [Architecture Decision Record](../../Artifacts/Architecture%20Decision%20Record.md). No parallel/duplicate implementation. | Code/migrations | Carry UC/BR IDs. |
| 5 | Test (reconcile) | Update changed expectations, delete scenarios the spec dropped, keep still-valid cases. Add missing flow/BR tests. | Tests per [Stack File](../../Artifacts/Stack%20File.md), [Test Case](../../Artifacts/Test%20Case.md) | Spec is the oracle. |
| 6 | Coverage audit & review | Matrix spec ↔ code ↔ tests; demo/review. | Coverage evidence, [Status Model](../../Status%20Model/Tested.md) | Evidence, not claims. |

## Change handling (brownfield)

| Case | What to change first | Code/test action |
|---|---|---|
| **New feature** | Add/extend UC + requirements | Implement new behavior; add tests. |
| **Behavior change** | Update UC/BR/flows | Reconcile affected code/tests in place. |
| **Bug (code wrong)** | Spec stays (confirms intent) | Fix code/tests to match spec. |
| **Bug (spec wrong)** | Fix spec first | Then reconcile code/tests to corrected spec. |

## Rules of thumb
- **Reverse-engineer before you rewrite.**
- **Reconcile, don't regenerate.** Never wholesale-regenerate a working module.
- **Slice big systems.** One module/bounded context at a time.
- **Baseline known debt explicitly.** Old issues go in [Open Questions](../../Artifacts/Open%20Questions.md) or a baseline, not hidden.

**Next:** [Phase C - Release and Handover](../Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md).
