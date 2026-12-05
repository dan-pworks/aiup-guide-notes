# Greenfield — Phase C: Transition (Release & Handover)

> Prove the increment works for real users and hand it over. Outcome: accepted, releasable system.

This phase applies [04 Transition](../../Phases/04%20Transition.md) to the increment produced in [Phase B](../Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md).

## Goal
Validate end-to-end behavior, obtain business acceptance, and ship with the supporting docs and operational readiness.

## Workflow

```mermaid
flowchart TD
    A[Increment ready: UCs Tested] --> B[13. End-to-end / journey tests]
    B --> C{E2E pass?}
    C -- no --> D[Fix code or fix spec -> reconcile]
    D --> B
    C -- yes --> E[14. Acceptance / UAT]
    E --> F[Record Acceptance Protocol]
    F --> G{Accepted?}
    G -- no --> D
    G -- yes --> H[Mark UCs Done; update req status]
    H --> I[15. User guide & release notes]
    I --> J[16. Operate & improve]
    J --> K([Release & handover])
    K --> L[Feedback -> next iteration]
```

## Steps

| # | Step | What to do | Artifact(s) | Gate |
|---|---|---|---|---|
| 13 | End-to-end / journey tests | Model business process (BPMN, lanes=actors). Derive one [Test Case](../../Artifacts/Test%20Case.md) per path; chain UCs in order; verify handover/state. | [Test Case](../../Artifacts/Test%20Case.md) (`docs/test_cases/TC-*.md`), [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md) | E2E passes |
| 14 | Acceptance | Run UAT per TC; record result/tester/date. Failure → fix code or fix spec (conscious choice). | [Acceptance Protocol](../../Artifacts/Acceptance%20Protocol.md) (`docs/acceptance/`) | Owner confirms |
| 15 | User guide & release notes | User guide from accepted UCs (actor-oriented, glossary terms). Release notes from specs/status (Done/changed/obsolete/verified) — not commits. | `docs/user_guide/`, `docs/release-notes.md`, [Glossary](../../Artifacts/Glossary.md) | Docs published |
| 16 | Operate & improve | Deploy/migrate/rollback verified; monitoring/support in place. Feedback becomes spec changes. | Runbooks/ops (project-specific), [Open Questions](../../Artifacts/Open%20Questions.md) | Ops ready |

## Acceptance decision rule

| Result | Action |
|---|---|
| TC passes | Record in [Acceptance Protocol](../../Artifacts/Acceptance%20Protocol.md); mark covered UCs [Done](../../Status%20Model/Done.md) when all rows pass + owner confirms. |
| TC fails (code wrong) | Fix code, re-test, record new row. Spec unchanged. |
| TC fails (spec wrong) | Update [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md) / [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md), reconcile, re-test. |
| Deferred | Log issue + owner; do not mark UC Done. |

## Exit gate
- [ ] In-scope [Test Case](../../Artifacts/Test%20Case.md)s pass.
- [ ] [Acceptance Protocol](../../Artifacts/Acceptance%20Protocol.md) recorded (tester/date/evidence).
- [ ] In-scope UCs marked [Done](../../Status%20Model/Done.md) with sign-off.
- [ ] User guide and release notes published.
- [ ] Deploy/migration/rollback/monitoring ready.

**Next:** feedback/new needs → [Phase A](../Phase%20A%20-%20Inception%20and%20Elaboration/Phase%20A%20-%20Baseline.md) (new scope) or [Phase B](../Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md) (spec change).