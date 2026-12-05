# Greenfield — Phase A: Inception & Elaboration (Baseline)

> Do this once per project (then refine). Outcome: a coherent, reviewed baseline — no code yet.

This phase combines [01 Inception](../../Phases/01%20Inception.md) and [02 Elaboration](../../Phases/02%20Elaboration.md) into a practical greenfield sequence. Each step reads earlier artifacts and produces the next.

## Goal
Agree **what** to build and **how** it is shaped, before construction: vision, requirements, domain model, architecture, and an initial use case baseline.

## Workflow

```mermaid
flowchart TD
    S([Start: new project]) --> V[1. Write Vision]
    V --> R[2. Requirements + Glossary]
    R --> EM[3. Entity Model]
    EM --> AR[4. Architecture: Stack + ADRs]
    AR --> UD[5. Use Case Diagram]
    UD --> SR[6. Spec baseline review]
    SR --> G{Gaps?}
    G -- yes --> OQ[Log/resolve OQ-*; fix specs]
    OQ --> SR
    G -- no --> CP([Checkpoint: baseline ready])
```

## Steps

| # | Step | What to do | Artifact(s) | Key links |
|---|---|---|---|---|
| 1 | Write the vision | Human-owned. State problem, target users/actors, goals, and explicit **non-goals**. ~1 page. | [Vision](../../Artifacts/Vision.md) (`docs/vision.md`) | Non-goals prevent scope creep. |
| 2 | Create requirements catalog | Derive FR/NFR/CON from vision; assign IDs (`FR-*`, `NFR-*`, `CON-*`); record assumptions. Put unknowns in OQ, not guesses. | [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md) (`docs/requirements.md`), [Glossary](../../Artifacts/Glossary.md) (`docs/glossary.md`), [Open Questions](../../Artifacts/Open%20Questions.md) (`docs/open_questions.md`) | FRs feed use cases; NFRs/CONs feed ADRs. |
| 3 | Build entity model | Identify entities, attributes, rules, relationships. Use glossary names; mark external boundaries. | [Entity Model](../../Artifacts/Entity%20Model.md) (`docs/entity_model.md`) | Data referenced by UCs must exist here. |
| 4 | Record architecture | Define layers, code locations, build/test commands; capture key decisions as ADRs linked to NFRs/constraints. | [Stack File](../../Artifacts/Stack%20File.md) (`docs/architecture/stack.md`), [Architecture Decision Record](../../Artifacts/Architecture%20Decision%20Record.md) (`docs/architecture/decisions/ADR-*.md`) | Agent builds within this; deviations = questions. |
| 5 | Draw use case diagram | Map actors to UCs; confirm every FR maps to ≥1 UC and every UC traces to a FR. | [Use Case Diagram](../../Artifacts/Use%20Case%20Diagram.md) (`docs/use_cases.puml`), [Use Case](../../Unit%20Case/Use%20Case.md) | IDs must match spec filenames. |
| 6 | Review spec baseline | Check consistency/traceability/testability; fix specs. Baseline known accepted findings. | All above + [Open Questions](../../Artifacts/Open%20Questions.md) | Clean baseline before code. |

## Checkpoint (exit gate)
- [ ] [Vision](../../Artifacts/Vision.md) agreed (goals + non-goals).
- [ ] [Requirements Catalog](../../Artifacts/Requirements%20Catalog.md) + [Glossary](../../Artifacts/Glossary.md) have IDs/priorities.
- [ ] [Entity Model](../../Artifacts/Entity%20Model.md) matches glossary and requirement data.
- [ ] [Stack File](../../Artifacts/Stack%20File.md) + ADRs make the architecture explicit.
- [ ] [Use Case Diagram](../../Artifacts/Use%20Case%20Diagram.md) covers in-scope requirements.
- [ ] Blocking [Open Questions](../../Artifacts/Open%20Questions.md) resolved or owned.

**Next:** [Phase B - Build Use Cases](../Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md).
