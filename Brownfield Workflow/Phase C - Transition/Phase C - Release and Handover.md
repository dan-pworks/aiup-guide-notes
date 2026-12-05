# Brownfield — Phase C: Transition (Release & Handover)

> Release changed behavior safely, with evidence and no regressions.

This phase applies [04 Transition](../../Phases/04%20Transition.md) to brownfield changes. It emphasizes regression safety and explicit acceptance of changed behavior.

## Goal
Prove the changed (and surrounding) behavior works end-to-end, get business acceptance, and release with operational confidence.

## Workflow

```mermaid
flowchart TD
    A[Reconciled & tested change] --> B[Regression + E2E journey tests]
    B --> C{Pass?}
    C -- no --> D[Fix code or fix spec -> reconcile]
    D --> B
    C -- yes --> E[UAT / acceptance]
    E --> F[Record Acceptance Protocol]
    F --> G{Accepted?}
    G -- no --> D
    G -- yes --> H[Mark UCs Done; update req status]
    H --> I[User guide & release notes]
    I --> J[Deploy/migrate/rollback/monitor]
    J --> K([Released])
```

## Steps

| # | Step | What to do | Artifact(s) | Gate |
|---|---|---|---|---|
| 1 | Regression + E2E tests | Run impacted UC tests and relevant [Test Case](../../Artifacts/Test%20Case.md) journeys. Include existing critical paths. | [Test Case](../../Artifacts/Test%20Case.md), automated tests per [Stack File](../../Artifacts/Stack%20File.md) | No regressions |
| 2 | Acceptance | UAT for changed behavior; record evidence. | [Acceptance Protocol](../../Artifacts/Acceptance%20Protocol.md) | Owner confirms |
| 3 | Decide failures consciously | Code wrong → fix code. Spec wrong/misaligned → update spec, then reconcile. | [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md), [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md) | No hidden mismatch |
| 4 | Update status/docs | Mark UCs [Done](../../Status%20Model/Done.md) when accepted; publish user guide/release notes from specs/status. | [Done](../../Status%20Model/Done.md), `docs/user_guide/`, `docs/release-notes.md`, [Glossary](../../Artifacts/Glossary.md) | Evidence-based |
| 5 | Operate & improve | Deploy with rollback plan; monitor; feed incidents/feedback back as spec changes. | Ops runbooks, [Open Questions](../../Artifacts/Open%20Questions.md) | Safe release |

## Brownfield release checklist
- [ ] Changed UCs and impacted journeys tested (no regressions).
- [ ] [Acceptance Protocol](../../Artifacts/Acceptance%20Protocol.md) recorded for changed behavior.
- [ ] Specs/code/tests in sync; UCs marked [Done](../../Status%20Model/Done.md) only with sign-off.
- [ ] Release notes describe accepted behavior changes (not just commits).
- [ ] Migration/rollback/monitoring ready.

**Next:** new change → [Phase B - Spec-First Evolution](../Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md); new scope → [Phase A](../Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md).