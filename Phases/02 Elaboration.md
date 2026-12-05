# Phase: Elaboration

> Understand the domain and fix the architecture before scaling construction.

## Purpose
Turn the agreed scope into a coherent, testable baseline: a domain model, a use case model, and explicit architecture decisions. Elaboration retires the big risks (domain misunderstanding, risky integrations, architectural unknowns) so construction can proceed use case by use case with confidence.

## Entry criteria
- Inception exit met: agreed [[../Artifacts/Vision|Vision]], initial [[../Artifacts/Requirements Catalog|Requirements Catalog]] and [[../Artifacts/Glossary|Glossary]].
- Known unknowns captured as [[../Artifacts/Open Questions|Open Questions]].

## Key activities
- Model the domain (entities, attributes, rules, relationships) and align it with the glossary.
- Map actors to use cases and produce the use case diagram; confirm requirement coverage.
- Specify the first/highest-risk use cases to validate the model and surface gaps.
- Decide and record the technical stack and key decisions (ADRs), linked to NFRs/constraints.
- Review specs against each other (consistency, traceability, missing failure paths, testability).
- (Brownfield) reverse-engineer these artifacts from code/schema and baseline known gaps.

## Artifacts produced / updated
| Artifact | Role in this phase | Required |
|---|---|---|
| [[../Artifacts/Entity Model\|Entity Model]] (`docs/entity_model.md`) | Domain entities/relationships/rules. | Yes |
| [[../Artifacts/Use Case Diagram\|Use Case Diagram]] (`docs/use_cases.puml`) | Actors ↔ UCs; coverage map. | Yes |
| [[../Artifacts/Use Case Specification\|Use Case Specification]] (`docs/use_cases/UC-*.md`) | First/high-risk UCs specified (Draft/Reviewed). | Yes (initial set) |
| [[../Artifacts/Stack File\|Stack File]] (`docs/architecture/stack.md`) | Layers, locations, build/test commands, integration layer. | Yes |
| [[../Artifacts/Architecture Decision Record\|Architecture Decision Record]] (`docs/architecture/decisions/ADR-*.md`) | Key decisions tied to NFRs/constraints. | Yes |
| [[../Artifacts/Requirements Catalog\|Requirements Catalog]] / [[../Artifacts/Glossary\|Glossary]] | Refined for consistency with the model. | Update |
| [[../Artifacts/Open Questions\|Open Questions]] (`docs/open_questions.md`) | Gaps found during modeling/spec review. | As needed |

## Workflow
```mermaid
flowchart TD
    A[Inception baseline] --> B[Build Entity Model]
    B --> C[Create Use Case Diagram & map FRs to UCs]
    C --> D[Specify first / high-risk UCs]
    D --> E[Define Stack File & ADRs]
    E --> F[Spec review: consistency, traceability, testability]
    F --> G{Gaps or contradictions?}
    G -- spec gap --> H[Log/resolve OQ-*; fix specs]
    H --> F
    G -- no --> I{Architecture & model stable?}
    I -- no --> B
    I -- yes --> J[Baselined for Construction]
```

## Exit criteria (gate)
- [ ] Entity model covers the domain and matches glossary/UC data.
- [ ] Use case diagram covers in-scope requirements (no orphan FR/UC).
- [ ] Highest-risk UCs specified and reviewed (no blocking OQ).
- [ ] Stack file and key ADRs recorded; architecture is explicit.
- [ ] Spec review clean (or known findings baselined with owners).

## Common pitfalls
- Skipping architecture and "figuring it out in code" (drift).
- Over-specifying every UC in detail before learning anything — specify enough to de-risk, then iterate.
- Letting diagram/spec/model names diverge (breaks traceability). 

**Next:** [[03 Construction]] builds and tests use case by use case against this baseline.