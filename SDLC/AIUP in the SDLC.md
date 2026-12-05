# AIUP in the SDLC (Design & Architecture Flow)

This note explains, at a high level, how **AI Unified Process (AIUP)** fits into a normal **SDLC** (Software Development Life Cycle), with focus on the steps to **design and architect** an application.

> Scope: high-level, tech-stack agnostic. AIUP keeps the human as reviewer/approver; AI accelerates drafting, analysis, and consistency checks.


## Where AIUP fits

| SDLC concern                 | AIUP fit                                                                    |
| ---------------------------- | --------------------------------------------------------------------------- |
| Plan / Discover              | **Inception**: vision, scope, risks, initial requirements                   |
| Analyze / Architect          | **Elaboration**: use cases, domain model, architecture, ADRs, test strategy |
| Build / Test                 | **Construction**: spec-first per use case, implement, test, accept          |
| Release / Operate / Handover | **Transition**: stabilize, acceptance, deploy, hand over                    |

AIUP is not a separate SDLC; it is a **spec-driven way to run the SDLC** where specs are the source of truth.


## Design & architecture flow (AIUP view)

```mermaid
flowchart TD
    A[Business need / problem] --> B[Inception: frame the system]
    B --> B1[Vision & scope]
    B --> B2[Initial requirements + glossary]
    B --> B3[Risks / open questions]
    B1 --> G1{Review/approve baseline?}
    B2 --> G1
    B3 --> G1
    G1 -- no --> B
    G1 -- yes --> C[Elaboration: design the solution]
    C --> C1[Use-case model\nactors + key flows]
    C --> C2[Entity/domain model]
    C --> C3[Architecture & stack]
    C --> C4[ADRs for key decisions]
    C --> C5[Test strategy / acceptance approach]
    C1 --> G2{Architecture baseline ready?}
    C2 --> G2
    C3 --> G2
    C4 --> G2
    C5 --> G2
    G2 -- no, refine --> C
    G2 -- yes --> D[Construction: build per use case]
    D --> D1[Use-case spec -> test cases]
    D1 --> D2[Implement -> test -> accept]
    D2 --> D3{More use cases?}
    D3 -- yes --> D
    D3 -- no --> E[Transition: release & handover]
    E --> F[Operate / learn / next iteration]
    F -. feedback .-> B
```

## Step-by-step (what to do, in order)

| Step | SDLC moment | AIUP phase | Main question | Key artifacts (output) |
|---:|---|---|---|---|
| 1 | Understand the problem | Inception | Why are we building this, and for whom? | [Vision](../Artifacts/Vision.md), [Glossary](../Artifacts/Glossary.md) |
| 2 | Define scope | Inception | What is in/out for this release? | [Requirements (F/NF)](../Artifacts/Requirements%20Catalog.md), [Open Questions](../Artifacts/Open%20Questions.md) |
| 3 | Model behavior | Elaboration | What must the system do? | [Use Case Diagram](../Artifacts/Use%20Case%20Diagram.md), [Use Case Specification](../Artifacts/Use%20Case%20Specification.md) |
| 4 | Model the domain | Elaboration | What are the core concepts/data? | [Entity Model](../Artifacts/Entity%20Model.md) |
| 5 | Design architecture | Elaboration | How will it be structured and why? | [Architecture & Tech Stack](../Artifacts/Stack%20File.md), [ADR](../Artifacts/Architecture%20Decision%20Record.md) |
| 6 | Define proof | Elaboration | How will we verify it? | [Test Case](../Artifacts/Test%20Case.md) approach, [Acceptance Protocol](../Artifacts/Acceptance%20Protocol.md) approach |
| 7 | Build incrementally | Construction | Does each use case meet its spec? | Implemented UC + tests + acceptance evidence, tracked by [Status Model](../AI%20Unified%20Process%20-%20SDD%20Guide.md#6-status-model) |
| 8 | Release/handover | Transition | Is it safe and ready to run? | Accepted release, handover notes, updated docs |


## How "design and architecture" is decided

Use this simple rule: **decide at the right level, then record it**.

| Decision | Where to record | When |
|---|---|---|
| Product goal/scope | Vision / Requirements | Inception |
| User-visible behavior | Use-case model/spec | Elaboration (detail refined in Construction) |
| Domain concepts/rules | Entity model + glossary | Elaboration |
| Structural/tech choice | Architecture & Tech Stack | Elaboration |
| Significant trade-off ("why this, not that") | ADR | When the decision matters or is hard to reverse |
| "Is this ready?" | Status + acceptance record | Construction/Transition |

```mermaid
flowchart LR
    N[Need] --> V[Vision/Requirements]
    V --> U[Use Cases]
    U --> M[Entity Model]
    U --> A[Architecture]
    M --> A
    A --> ADR[ADRs]
    U --> T[Test/Acceptance]
    A --> T
    T --> B[Build per use case]
```


## Greenfield vs brownfield

| Context | How SDLC/architecture starts |
|---|---|
| **Greenfield** | Start at Step 1: define vision/scope, then design architecture from requirements. See [Greenfield Workflow](../Greenfield%20Workflow/Phase%20A%20-%20Inception%20and%20Elaboration/Phase%20A%20-%20Baseline.md). |
| **Brownfield** | Start with inventory/reverse-engineering: capture current architecture/behavior first, then evolve spec-first. See [Brownfield Workflow](../Brownfield%20Workflow/Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md). |


## Minimal "ready to build" checklist

Before heavy implementation, confirm:
- [ ] Vision/scope is clear and reviewed.
- [ ] Key use cases are identified (happy + main alternate/error flows).
- [ ] Entity/domain terms are defined.
- [ ] Architecture/stack and major ADRs are recorded.
- [ ] Test/acceptance approach is known.
- [ ] Open questions/risks are visible.


## Related notes

- [README](../README.md)
- [AI Unified Process - SDD Guide](../AI%20Unified%20Process%20-%20SDD%20Guide.md)
- [Phases overview](../Phases/01%20Inception.md)
- [Artifacts](../Artifacts/Vision.md)
- [Status Model](../AI%20Unified%20Process%20-%20SDD%20Guide.md#6-status-model)