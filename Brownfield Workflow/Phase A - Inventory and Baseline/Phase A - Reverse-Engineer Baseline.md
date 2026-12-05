# Brownfield — Phase A: Inventory & Baseline

> Understand what exists, document it truthfully, then make it safe to change.

This phase combines [01 Inception](../../Phases/01%20Inception.md) and [02 Elaboration](../../Phases/02%20Elaboration.md) for an existing system. Goal: a **trustworthy spec baseline** of actual behavior — not a wish list, not a rewrite.

## Goal
Build evidence-based artifacts that reflect how the system really works, so future changes can be spec-first and reconciled safely.

## Workflow

```mermaid
flowchart TD
    S([Existing system]) --> INV[1. Inventory the system]
    INV --> RE[2. Reverse-engineer artifacts]
    RE --> RV[3. Review with domain experts]
    RV --> G{Mismatch / gap?}
    G -- yes --> FIX[Correct specs; baseline known gaps as OQ/debt]
    FIX --> RV
    G -- no --> TR[4. Establish traceability & guardrails]
    TR --> P[5. Choose path: maintain or modernize]
    P --> CP([Baseline ready for spec-first change])
```

## Steps

| # | Step | What to do | Artifact(s) | Key links |
|---|---|---|---|---|
| 1 | Inventory the system | Identify modules/bounded contexts, entry points (UI/APIs/jobs), data stores, integrations, auth. Slice large codebases by module. | Inventory notes (project) + [Stack File](../../Artifacts/Stack%20File.md) input | Work one slice at a time. |
| 2 | Reverse-engineer baseline | Read code, tests, config, schema to produce specs that reflect *actual* behavior (not intended behavior). | [Vision](../../Artifacts/Vision.md), [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md), [Glossary](../../Artifacts/Glossary.md), [Entity Model](../../Artifacts/Entity%20Model.md), [Use Case Diagram](../../Artifacts/Use%20Case%20Diagram.md), [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md), [Stack File](../../Artifacts/Stack%20File.md), [Architecture Decision Record](../../Artifacts/Architecture%20Decision%20Record.md) | Same artifact set as greenfield. |
| 3 | Review and baseline | RE + engineer walk specs against reality/stakeholders. Correct mismatches. Mark known pre-existing gaps as baselined (not "fixed by hiding"). | [Open Questions](../../Artifacts/Open%20Questions.md), all specs above | Only *new* problems should fail future checks. |
| 4 | Traceability & guardrails | Link FR ↔ UC ↔ BR ↔ test. Add/confirm architecture/traceability checks where feasible. | [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md), [Use Case Specification](../../Artifacts/Use%20Case%20Specification.md), [Test Case](../../Artifacts/Test%20Case.md) | Drift becomes visible. |
| 5 | Choose path | **Maintain:** keep stack, evolve by spec changes. **Modernize:** keep specs as behavior contract, change stack behind them. | [Stack File](../../Artifacts/Stack%20File.md), [Architecture Decision Record](../../Artifacts/Architecture%20Decision%20Record.md) | Specs outlive the stack. |

## Maintain vs Modernize

| Path | When | What stays stable | What changes |
|---|---|---|---|
| **Maintain** | Stack is fine; behavior needs to evolve | Stack + specs | Code/tests reconciled to spec changes |
| **Modernize** | Stack/architecture must change | Specs (behavior contract) | Stack/implementation behind the specs |

## Exit gate
- [ ] System inventory/slice defined.
- [ ] Baseline artifacts exist and reflect actual behavior.
- [ ] Domain experts reviewed; mismatches corrected or recorded as [Open Questions](../../Artifacts/Open%20Questions.md)/baselined debt.
- [ ] [Stack File](../../Artifacts/Stack%20File.md) / ADRs capture the real architecture.
- [ ] Traceability established for the slice.

**Next:** [Phase B - Spec-First Evolution](../Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md).
