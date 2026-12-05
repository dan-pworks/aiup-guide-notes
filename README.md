# AI Unified Process (AIUP) — Spec-Driven Development Notes

## Introduction

This repository is my own interpretation and understanding of the **AI Unified Process (AIUP)**. I’m documenting it to explain and describe how AIUP works, based on the official AIUP resources and the notes in this vault. This is a learning/reference guide, not an official specification.


## Start here (learning path)

1. Read this page for the big picture.

2. Read the [AI Unified Process - SDD Guide.md](AI%20Unified%20Process%20-%20SDD%20Guide.md) for the full process (artifacts, phases, status, checklists).

3. Walk through one example (same requirements, different stack):
   - [Spring Boot Web App](Examples/Spring%20Boot%20Web%20App/README.md)
   - [iOS/iPad App](Examples/iOS-iPad%20App/README.md)
   
4. Start your own project: copy an example's `docs/` skeleton, adapt `vision.md` / `requirements.md` / `stack.md`, then work use case by use case.

5. To see how **AIUP** fits in a typical **SDLC** and how to approach design/architecture, see [AIUP in the SDLC process](SDLC/AIUP%20in%20the%20SDLC.md).

| Starting point            | What to do first                                                          | Then                                                                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Greenfield** (new)      | Write [Vision](Artifacts/Vision.md) + baseline docs (Phase A)             | Build per UC: spec → implement → test → audit ([workflow](Greenfield%20Workflow/Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md))                  |
| **Brownfield** (existing) | Inventory and reverse-engineer real behavior into the same docs (Phase A) | Evolve spec-first: update spec, reconcile code/tests ([workflow](Brownfield%20Workflow/Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md)) |


## What is AIUP?

AIUP is a **Spec-Driven Development (SDD)** methodology where **requirements/specs are the source of truth** (not code). You describe *what the system must do* (behavior), then *use AI to help implement and test it* — while keeping specs, code, and tests aligned over time.

In practice:

- Nothing gets built without a Use Case.
- Nothing is “done” without tests traceable to requirements.
- When behavior changes, **update the spec first**, then reconcile code/tests to the spec.

```mermaid
flowchart LR
    S[Specs / Use Cases] --> C[Code]
    S --> T[Tests]
    C <--> T
    S ---|source of truth| S
```


## Core principles

| Principle            | What it means for engineers                                            |
| -------------------- | ---------------------------------------------------------------------- |
| Requirements-centric | Use Cases/specs are living artifacts, not throwaway prompts.           |
| AI-assisted          | AI drafts/generates; humans own decisions, review, and business rules. |
| Iterative            | Specs, code, and tests evolve in small increments.                     |
| Test-protected       | Tests lock expected behavior so changes are safe.                      |
| Stakeholder-centric  | Business validation happens every iteration.                           |
| Traceable            | Requirements ↔ use cases ↔ rules ↔ tests ↔ code stay linked.           |


## Lifecycle (phases)

AIUP uses four phases, but **iteratively** (not waterfall). Each increment touches all phases and delivers working use cases.

```mermaid
flowchart LR
    I([Inception]) --> E([Elaboration])
    E --> C([Construction])
    C --> T([Transition])
    T -->|next increment| I
    T -->|spec change| C
```

| Phase                                          | Purpose                                  | Main output                        | Notes                           |
| ---------------------------------------------- | ---------------------------------------- | ---------------------------------- | ------------------------------- |
| [01 Inception](Phases/01%20Inception.md)       | Agree on problem, scope, goals/non-goals | Vision + initial requirements      | Define what “in scope” means    |
| [02 Elaboration](Phases/02%20Elaboration.md)   | Baseline domain and architecture         | Entity model, UC model, Stack/ADRs | De-risk before scaling build    |
| [03 Construction](Phases/03%20Construction.md) | Build spec-first, per use case           | Working, tested use cases          | Spec → implement → test → audit |
| [04 Transition](Phases/04%20Transition.md)     | Accept and release                       | Accepted increment, docs, release  | UAT evidence, handover          |


## Artifacts (*the backbone*)

Artifacts live in `docs/` in a real project and are versioned with code. This repo includes a how-to + template for each:

| Artifact                     | Why it exists                             | Note                                                                          |
| ---------------------------- | ----------------------------------------- | ----------------------------------------------------------------------------- |
| Vision                       | Goals, users, scope, non-goals            | [Vision](Artifacts/Vision.md)                                                 |
| Requirements Catalog         | FR/NFR/Constraints with IDs               | [Requirements Catalog](Artifacts/Requirements%20Catalog.md)                   |
| Glossary                     | Shared Domain Language                    | [Glossary](Artifacts/Glossary.md)                                             |
| Entity Model                 | Domain Entities/Rules/Relationships       | [Entity Model](Artifacts/Entity%20Model.md)                                   |
| Stack File                   | Layers, locations, build/test commands    | [Stack File](Artifacts/Stack%20File.md)                                       |
| Architecture Decision Record | Key decisions (ADR-*) with rationale      | [Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md) |
| Use Case Diagram             | Actors ↔ use cases (coverage map)         | [Use Case Diagram](Artifacts/Use%20Case%20Diagram.md)                         |
| Use Case Specification       | Behavior contract for one use case (UC-*) | [Use Case Specification](Artifacts/Use%20Case%20Specification.md)             |
| Test Case                    | End-to-end journey across UCs (TC-*)      | [Test Case](Artifacts/Test%20Case.md)                                         |
| Open Questions               | Gaps/ambiguities (OQ-*) — never guess     | [Open Questions](Artifacts/Open%20Questions.md)                               |
| Acceptance Protocol          | UAT evidence/sign-off                     | [Acceptance Protocol](Artifacts/Acceptance%20Protocol.md)                     |


## Use Case = Unit of work

A **Use Case** is the central unit: one actor goal, one observable outcome. It drives implementation, tests, and acceptance.

- How to determine/document a UC: [Use Case](Unit%20Case/Use%20Case.md)
- Lifecycle status (human-owned gates): [Draft](Status%20Model/Draft.md) → [Reviewed](Status%20Model/Reviewed.md) → [Approved](Status%20Model/Approved.md) → [Implemented](Status%20Model/Implemented.md) → [Tested](Status%20Model/Tested.md) → [Done](Status%20Model/Done.md)

```mermaid

flowchart LR
    D([Draft]) --> R([Reviewed]) --> A([Approved]) --> I([Implemented]) --> T([Tested]) --> Do([Done])
    
```


## Workflows

| Workflow   | When to use             | Entry point                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Greenfield | New project             | [Phase A - Baseline](Greenfield%20Workflow/Phase%20A%20-%20Inception%20and%20Elaboration/Phase%20A%20-%20Baseline.md)<br>[Phase B - Build Use Cases](Greenfield%20Workflow/Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md) <br>[Phase C - Release and Handover](Greenfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md)                                                |
| Brownfield | Existing project/system | [Phase A - Reverse-Engineer Baseline](Brownfield%20Workflow/Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md)<br>[Phase B - Spec-First Evolution](Brownfield%20Workflow/Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md)<br>[Phase C - Release and Handover](Brownfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md) |

**Brownfield rule of thumb:** reverse-engineer before you rewrite; reconcile, don’t regenerate.


## Examples (end-to-end)

Two small examples show the same AIUP doc set for the same requirements (Google/Apple sign-in, show name/email, show error on failure) — one per stack:

| Example | What it shows |
|---|---|
| [Spring Boot Web App](Examples/Spring%20Boot%20Web%20App/README.md) | Full `docs/` artifacts + how to run AIUP, prompts/skills/agent setup, and next steps to scaffold/build a Spring Boot app. |
| [iOS/iPad App](Examples/iOS-iPad%20App/README.md) | Full `docs/` artifacts + how to run AIUP, prompts/skills/agent setup, and next steps to scaffold/build a SwiftUI app. |

Each example includes a ready-to-copy `docs/` skeleton (vision, requirements, glossary, entity model, stack, ADR, UC diagram/specs, test case, open questions, acceptance).


## Repository map

```text
.
├── README.md
├── AI Unified Process - SDD Guide.md      # main detailed guide
├── Artifacts/                              # artifact how-to + templates
├── Phases/                                 # 01-04 phase notes
├── Status Model/                           # Draft..Done
├── Unit Case/                              # use case guide + template
├── Greenfield Workflow/                    # Phase A/B/C
├── Brownfield Workflow/                    # Phase A/B/C
└── Examples/                               # end-to-end examples (Spring Boot, iOS/iPad)
```


## SDD with Agents and AIUP

A small companion section comparing AIUP with the "Spec-Driven Development with Coding Agents" workflow (DeepLearning.AI + JetBrains, Paul Everitt).

[Full Course: Spec-Driven Development with Coding Agents](https://www.youtube.com/watch?v=hy8UstR2NEg&list=PLLzm-4pQz1NE) by JetBrains and DeepLearningAI

- **What it is (summary):** write a project *constitution* (`mission`, `tech stack`, `roadmap`), then build each feature in a loop: **plan spec -> implement -> validate/human review -> replan**, using Git branches/small commits to keep changes controlled.

- **Key files:** `specs/mission.md`, `specs/tech-stack.md`, `specs/roadmap.md`, plus per-feature `plan/requirements/validation` specs and a `CHANGELOG.md`.

- **Why read it:** a lightweight, agent-friendly loop that complements AIUP's full lifecycle and traceability.

Notes:
- [01 Spec-Driven Development with Coding Agents](SDD%20with%20Agents/Spec-Driven%20Development%20with%20Coding%20Agents.md)
- [02 AIUP vs SDD with Agents](SDD%20with%20Agents/AIUP%20vs%20SDD%20with%20Agents.md)


## References

### AIUP
Official / primary sources:

- AI Unified Process (GitHub org): https://github.com/ai-unified-process
- AIUP Methodology: https://unifiedprocess.ai/methodology.html
- AIUP Tools: https://unifiedprocess.ai/tools.html
- AIUP Tutorial: https://unifiedprocess.ai/tutorial.html
- AIUP Marketplace (plugins): https://github.com/AI-Unified-Process/marketplace
- [Spec-driven Development: How AI Changed Everything (And Nothing) by Simon Martinelli @ Spring I/O 26](https://www.youtube.com/watch?v=35dH6q18UtI&t=1263s) (YouTube video)

Additional context (by the AIUP presenter, Simon Martinelli):

- Simon Martinelli’s site: https://martinelli.ch

> Note: AIUP is an evolving methodology. When in doubt, prefer the official sources above over these notes.

### Spec-Driven Development with Coding Agents
Official / primary sources:

- [Full Course: Spec-Driven Development with Coding Agents](https://www.youtube.com/watch?v=hy8UstR2NEg&list=PLLzm-4pQz1NE) by JetBrains and DeepLearningAI (YouTube video)
- [Spec-Driven Development with Coding Agents](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) DeepLearningAI Course

Additional context:

- [DeepLearningAI](https://www.deeplearning.ai)
- [JetBrains](https://www.jetbrains.com)


## License & Disclaimer

**License:** This work is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.

**Copyright:** © 2026 Dan Parra.

**Disclaimer:** This repository is an independent personal interpretation and learning reference. It is not official and is not affiliated with, endorsed by, or sponsored by Simon Martinelli, AI Unified Process, or unifiedprocess.ai.

**Trademarks:** "AI Unified Process", "AIUP", and any related names or marks belong to their respective owners. Referenced third-party materials remain subject to their own licenses and terms. "Spec-Driven Development with Coding Agents" related content belonging to their respective owners.