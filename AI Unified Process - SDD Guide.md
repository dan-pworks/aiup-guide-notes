# AI Unified Process (AIUP) — Spec-Driven Development Guide

> Specs at the center. AI handles the rest.

This guide explains how to apply the **AI Unified Process (AIUP)** for Spec-Driven Development (SDD) in any project, **greenfield** (new) or **brownfield** (existing), regardless of tech stack. The process is the core; tooling can automate parts of it, but the artifacts and discipline work even when you run the steps manually with any AI coding agent.

**Sources (official):** [AI Unified Process](https://github.com/ai-unified-process) · [Methodology](https://unifiedprocess.ai/methodology.html) · [Tools](https://unifiedprocess.ai/tools.html) · [Tutorial](https://unifiedprocess.ai/tutorial.html). Created by Simon Martinelli.


## 1. What AIUP is

AIUP is a spec-driven development methodology where **requirements — not code — are the source of truth**. You describe the *behavior of the system* (what it must do), not the implementation (how code does it). Specifications are living artifacts, kept in the repository next to the code, and maintained for the life of the system.

- Nothing is built without a use case.
- Nothing reaches production without tests traceable to requirements.
- When behavior changes, the specification changes first; code and tests are reconciled to it (not regenerated from scratch).

**How this differs from "spec-first" prompting:** a one-off spec/prompt written to generate a feature and then discarded is level-1 SDD. AIUP is **level 2 (spec-anchored)**: the spec stays, is updated on every change, and is what the agent (and the team) reads before touching code. This is what makes long-lived systems and brownfield work possible.

**Heritage:** the Rational Unified Process (RUP) adapted for AI-driven workflows — use-case-driven, architecture-centric, iterative and incremental.


## 2. Core principles

1. **Requirements-centric** — Use cases are owned by requirements engineering and kept for the life of the system (not throwaway prompts).
2. **AI-assisted** — AI does the tedious drafting/generation; humans own decisions, business logic, and review.
3. **Iterative improvement** — Specs, code, and tests evolve together in short cycles. Perfect upfront specs are neither possible nor required.
4. **Test-protected** — Tests capture expected behavior so AI-driven changes can be made safely.
5. **Stakeholder-centric** — Business review/validation at every iteration.
6. **Traceable** — Every line of behavior traces back to a requirement (use case / business rule IDs carried into code and tests).

Non-negotiables (never cut): validation at trust boundaries, error handling that prevents data loss, security, accessibility, and anything the stakeholder asked for.


## 3. The artifacts (the backbone)

These files carry the process. Each step reads earlier artifacts and produces/updates its own. Keep them in version control (`docs/` is the conventional location). Each artifact has a guide with how-to and a template.

| Artifact                                                                                                               | Purpose                                                                                       | Produced / owned by                              |
| ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [Vision](Artifacts/Vision.md) (`docs/vision.md`)                                                                       | Product goal, users, scope, and **non-goals**. The source of truth for everything downstream. | Human (written/reviewed)                         |
| [Requirements Catalog](Artifacts/Requirements%20Catalog.md) (`docs/requirements.md`)                                   | Requirements catalog: functional (user stories) + non-functional + constraints, with IDs.     | Drafted by AI, reviewed by Requirements Engineer |
| [Glossary](Artifacts/Glossary.md) (`docs/glossary.md`)                                                                 | Domain terms, used consistently in specs and tests.                                           | With requirements                                |
| [Entity Model](Artifacts/Entity%20Model.md) (`docs/entity_model.md`)                                                   | Domain entities, attributes, rules, relationships (ER).                                       | Drafted by AI, reviewed                          |
| [Stack File](Artifacts/Stack%20File.md) (`docs/architecture/stack.md`)                                                 | The technical layers and how each is built/tested (the "stack file").                         | Decided per project                              |
| [Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md) (`docs/architecture/decisions/ADR-*.md`) | Architecture Decision Records (ADR-*), linked to NFRs/constraints.                            | Team; supersede, don't rewrite                   |
| [Use Case Diagram](Artifacts/Use%20Case%20Diagram.md) (`docs/use_cases.puml`)                                          | Use case diagram (actors ↔ use cases).                                                        | From requirements                                |
| [Use Case Specification](Artifacts/Use%20Case%20Specification.md) (`docs/use_cases/UC-*.md`)                           | Use case specifications (the unit of implementation, testing, acceptance).                    | Drafted by AI, owned by Requirements Engineer    |
| [Test Case](Artifacts/Test%20Case.md) (`docs/test_cases/TC-*.md`)                                                      | End-to-end test cases (journeys chaining use cases, often derived from a business process).   | From use cases / business process                |
| [Open Questions](Artifacts/Open%20Questions.md) (`docs/open_questions.md`)                                             | Gaps/ambiguities recorded as OQ-* (never guessed in code).                                    | Anyone; answered by product owner/RE             |
| [Acceptance Protocol](Artifacts/Acceptance%20Protocol.md) (`docs/acceptance/`)                                         | Acceptance protocol per test case (result, tester, date).                                     | Transition / UAT                                 |

**Rule:** gaps in a specification never become guesses. Record them as open questions (`OQ-*`); a blocking question stops the affected use case until answered.


## 4. Phases and the iteration model

AIUP runs four phases, but **not as a single waterfall pass**. Each iteration touches all four phases and delivers working use cases (iterative + incremental). Early iterations weigh requirements/architecture; later ones weigh construction/tests. Each phase has a detailed note (purpose, artifacts, workflow, gates).

| Phase | Purpose | Core artifacts | Detail |
|---|---|---|---|
| [01 Inception](Phases/01%20Inception.md) | Agree on the problem, scope, goals/non-goals. | [Vision](Artifacts/Vision.md), [Requirements Catalog](Artifacts/Requirements%20Catalog.md), [Glossary](Artifacts/Glossary.md), [Open Questions](Artifacts/Open%20Questions.md) | [Open note](Phases/01%20Inception.md) |
| [02 Elaboration](Phases/02%20Elaboration.md) | Baseline the domain and architecture; de-risk. | [Entity Model](Artifacts/Entity%20Model.md), [Use Case Diagram](Artifacts/Use%20Case%20Diagram.md), [Use Case Specification](Artifacts/Use%20Case%20Specification.md), [Stack File](Artifacts/Stack%20File.md), [ADR](Artifacts/Architecture%20Decision%20Record.md) | [Open note](Phases/02%20Elaboration.md) |
| [03 Construction](Phases/03%20Construction.md) | Build & test use cases spec-first, slice by slice. | [Use Case Specification](Artifacts/Use%20Case%20Specification.md), code+tests, [Test Case](Artifacts/Test%20Case.md) | [Open note](Phases/03%20Construction.md) |
| [04 Transition](Phases/04%20Transition.md) | Accept, document, release, hand over. | [Test Case](Artifacts/Test%20Case.md), [Acceptance Protocol](Artifacts/Acceptance%20Protocol.md), user guide, release notes | [Open note](Phases/04%20Transition.md) |

### Flow (iterative, not waterfall)

```mermaid
flowchart LR
    I([Inception]) --> E([Elaboration])
    E --> C([Construction])
    C --> T([Transition])
    T -->|feedback / next increment| I
    T -->|spec change to existing UC| C

    subgraph iteration [Each iteration touches all phases]
        direction LR
        I -.-> E -.-> C -.-> T
    end
```

- **[Inception](Phases/01%20Inception.md)** — clarify vision, scope, key requirements. Outcome: agreed vision and initial requirements.
- **[Elaboration](Phases/02%20Elaboration.md)** — nail down domain and architecture. Outcome: entity model, use case model, stack/ADRs, baseline specs.
- **[Construction](Phases/03%20Construction.md)** — build use case by use case (spec → implement → test → coverage). Outcome: working, tested use cases.
- **[Transition](Phases/04%20Transition.md)** — hand over: acceptance, user guide, release notes, production readiness. Outcome: accepted, releasable system.


## 5. The use case: the unit of work

A **system use case** is the central unit. It drives analysis, design, implementation, testing, and acceptance (use-case-driven development).

> Full guide (how to determine & document a UC, example, and a copy-paste template): [Use Case](Unit%20Case/Use%20Case.md).

A good `UC-*.md` specification contains:
- **ID & name**, status, linked requirement IDs (and relevant NFRs/constraints it must prove).
- **Primary/secondary actors** and trigger.
- **Preconditions** and **postconditions** (success and failure).
- **Main success scenario** — numbered steps, concrete (what the actor sees/does and how the system responds; name data, not widgets).
- **Alternative/exception flows** — every step that can fail has a defined path.
- **Business rules** (BR-*) — testable, unambiguous.
- (Optional) Entry **layers** offered (e.g. UI, API, Service) when a use case is exposed through more than one interface; mockups/contract references when they exist (the spec stays authoritative for behavior/rules/messages).

Keep use cases **disjoint** (a step belongs to one use case). Chain use cases through data/state (one use case's postcondition satisfies the next's precondition) and model end-to-end journeys as **test cases / business processes**, not by merging use cases.


## 6. Status model (who decides what)

Status is a human decision; tools/agents may suggest, but people own the gates. Each status has its own note with summary, evidence, example, and a template.

```mermaid
flowchart LR
    D([Draft]) --> R([Reviewed])
    R --> A([Approved])
    A --> I([Implemented])
    I --> T([Tested])
    T --> Do([Done])
    Do -.->|spec change / new scope| D
```

| Status | Meaning | Who sets it | Note |
|---|---|---|---|
| **Draft** | Spec written, not reviewed. | Set when the use case spec is created. | [Draft](Status%20Model/Draft.md) |
| **Reviewed** | Spec reviewed (references/consistency/ambiguity checked) and findings fixed. | A person, after a clean spec review. | [Reviewed](Status%20Model/Reviewed.md) |
| **Approved** | Product owner agrees to build it. | Product owner (a decision, not a command). | [Approved](Status%20Model/Approved.md) |
| **Implemented** | All units of the spec have code (including NFRs/constraints the UC must prove). | A person; coverage audit may suggest. | [Implemented](Status%20Model/Implemented.md) |
| **Tested** | All units have tests and the suite passes. | A person; coverage audit may suggest. | [Tested](Status%20Model/Tested.md) |
| **Done** | Accepted by the business. | Set on acceptance confirmation (all acceptance rows passed). | [Done](Status%20Model/Done.md) |

Notes:
- Implement/test steps should **not** silently flip status; they report. Coverage reports what's missing and suggests the next status.
- Requirement status follows the use cases that realize it (update during review/release checkpoints, not obsessively after every step).


## 7. Greenfield workflow (new project) — step by step

Run this as short iterations. **One focused session per step**; each step reads from `docs/`, so you don't depend on chat memory.

> Worked example: [Spring Boot Web App](Examples/Spring%20Boot%20Web%20App/README.md) or [iOS/iPad App](Examples/iOS-iPad%20App/README.md) (complete filled-in `docs/` set for a small increment).

| Phase | Focus | Detailed note |
|---|---|---|
| Phase A — Inception / Elaboration | Build the spec/architecture baseline (no code) | [Phase A - Baseline](Greenfield%20Workflow/Phase%20A%20-%20Inception%20and%20Elaboration/Phase%20A%20-%20Baseline.md) |
| Phase B — Construction | Specify → implement → test → audit per use case | [Phase B - Build Use Cases](Greenfield%20Workflow/Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md) |
| Phase C — Transition | E2E tests, acceptance, docs, release | [Phase C - Release and Handover](Greenfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md) |

### Phase A — Inception / Elaboration (do once, then refine)
See [Phase A - Baseline](Greenfield%20Workflow/Phase%20A%20-%20Inception%20and%20Elaboration/Phase%20A%20-%20Baseline.md) for the full diagram/table.

1. **Write the vision** — human. ([Vision](Artifacts/Vision.md), `docs/vision.md`)
   - Problem, target users, goals, and explicit **non-goals**. ~1 page.
2. **Create requirements catalog + glossary.** ([Requirements Catalog](Artifacts/Requirements%20Catalog.md), [Glossary](Artifacts/Glossary.md), [Open Questions](Artifacts/Open%20Questions.md))
   - FR/NFR/CON with IDs; unknowns as OQ-*, not guesses.
3. **Build the entity model.** ([Entity Model](Artifacts/Entity%20Model.md), `docs/entity_model.md`)
   - Entities, attributes/rules, relationships; external boundaries explicit.
4. **Decide and record architecture.** ([Stack File](Artifacts/Stack%20File.md), [Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md))
   - Layers, locations, build/test commands; ADRs linked to NFRs/constraints.
5. **Draw the use case diagram.** ([Use Case Diagram](Artifacts/Use%20Case%20Diagram.md), [Use Case](Unit%20Case/Use%20Case.md))
   - Actors ↔ UCs; every FR maps to ≥1 UC and back.
6. **Review the spec baseline.** ([Open Questions](Artifacts/Open%20Questions.md))
   - Consistency/traceability/testability; fix specs; baseline accepted findings.

**Checkpoint:** coherent baseline (vision, requirements, glossary, entity model, stack/ADRs, use case diagram). No code yet.

### Phase B — Construction (repeat per use case)
See [Phase B - Build Use Cases](Greenfield%20Workflow/Phase%20B%20-%20Construction/Phase%20B%20-%20Build%20Use%20Cases.md) for the full diagram/table.

Pick the use case that unblocks others (few/no preconditions, visible value).

7. **Specify the use case.** ([Use Case Specification](Artifacts/Use%20Case%20Specification.md), [Use Case](Unit%20Case/Use%20Case.md), [Open Questions](Artifacts/Open%20Questions.md)) — status [Draft](Status%20Model/Draft.md).
8. **Review the use case spec.** — status [Reviewed](Status%20Model/Reviewed.md) → [Approved](Status%20Model/Approved.md) (owner decision).
9. **Implement the use case.** ([Stack File](Artifacts/Stack%20File.md), [Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md)) — bottom-up by layer; reconcile, don't guess. Evidence → [Implemented](Status%20Model/Implemented.md).
10. **Test the use case.** (per [Stack File](Artifacts/Stack%20File.md)) — spec-based (scenarios, flows, BRs allow/reject, postconditions). Evidence → [Tested](Status%20Model/Tested.md).
11. **Audit coverage.** — spec ↔ code ↔ tests matrix; fix gaps, don't relax spec.
12. **Demo & stakeholder review.** — feed changes back as spec updates (step 7/9).

Repeat 7–12 per use case until the iteration goal is met.

### Phase C — Transition (per release)
See [Phase C - Release and Handover](Greenfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md) for the full diagram/table.

13. **End-to-end / journey tests.** ([Test Case](Artifacts/Test%20Case.md), `TC-*`) — one test case per business-process path; verify UC handover.
14. **Acceptance.** ([Acceptance Protocol](Artifacts/Acceptance%20Protocol.md)) — record result/tester/date; fix code or spec by conscious choice. → [Done](Status%20Model/Done.md) on confirmed pass.
15. **User guide & release notes.** ([Glossary](Artifacts/Glossary.md)) — from accepted specs/status, not commits.
16. **Operate & improve.** — deploy/monitor; feedback re-enters as a spec change (section 9).


## 8. Brownfield workflow (existing project) — step by step

Goal: get a **documented, trustworthy baseline** of what the system actually does, then evolve it with the same forward workflow. Do not guess, and do not regenerate working code.

> Worked example: the [Examples](Examples/) show the target `docs/` shape; for brownfield, produce those same artifacts by reverse-engineering real behavior first (Phase A), then use the same spec-first loop per change.

| Phase                          | Focus                                                    | Detailed note                                                                                                                                          |
| ------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Phase A — Inventory & Baseline | Reverse-engineer real behavior into specs; baseline gaps | [Phase A - Reverse-Engineer Baseline](Brownfield%20Workflow/Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md) |
| Phase B — Spec-First Evolution | Change spec first; reconcile code/tests in place         | [Phase B - Spec-First Evolution](Brownfield%20Workflow/Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md)                  |
| Phase C — Transition           | Regression/E2E, acceptance, safe release                 | [Phase C - Release and Handover](Brownfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md)                         |

### Phase A — Inventory & Baseline
See [Phase A - Reverse-Engineer Baseline](Brownfield%20Workflow/Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md) for the full diagram/table.

1. **Inventory the system.** — modules/bounded contexts, entry points, data stores, integrations; slice large systems.
2. **Reverse-engineer into the same artifacts.** ([Vision](Artifacts/Vision.md), [Requirements Catalog](Artifacts/Requirements%20Catalog.md), [Glossary](Artifacts/Glossary.md), [Entity Model](Artifacts/Entity%20Model.md), [Use Case Diagram](Artifacts/Use%20Case%20Diagram.md), [Use Case Specification](Artifacts/Use%20Case%20Specification.md), [Stack File](Artifacts/Stack%20File.md), [Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md)) — reflect *actual* behavior.
3. **Review and baseline with domain experts.** ([Open Questions](Artifacts/Open%20Questions.md)) — correct mismatches; baseline known gaps.
4. **Establish traceability & guardrails.** ([Requirements Catalog](Artifacts/Requirements%20Catalog.md), [Use Case Specification](Artifacts/Use%20Case%20Specification.md), [Test Case](Artifacts/Test%20Case.md)) — make drift visible.
5. **Choose the path per slice.** — **Maintain** (keep stack) or **Modernize** (keep specs, change stack behind them).

### Phase B — Spec-First Evolution
See [Phase B - Spec-First Evolution](Brownfield%20Workflow/Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md) for the full diagram/table.

6. **Evolve via the forward workflow (spec-first).**
   - Update the spec first ([Use Case Specification](Artifacts/Use%20Case%20Specification.md), [Requirements Catalog](Artifacts/Requirements%20Catalog.md), [Glossary](Artifacts/Glossary.md), [Entity Model](Artifacts/Entity%20Model.md)), then **reconcile** code/tests per [Stack File](Artifacts/Stack%20File.md)/[Architecture Decision Record](Artifacts/Architecture%20Decision%20Record.md). Never regenerate a module wholesale.
   - Track unknowns in [Open Questions](Artifacts/Open%20Questions.md); verify with coverage and [Status Model](Status%20Model/Tested.md) evidence.

### Phase C — Transition
See [Phase C - Release and Handover](Brownfield%20Workflow/Phase%20C%20-%20Transition/Phase%20C%20-%20Release%20and%20Handover.md) for the full diagram/table.

- Regression + E2E journeys ([Test Case](Artifacts/Test%20Case.md)), acceptance ([Acceptance Protocol](Artifacts/Acceptance%20Protocol.md)), mark [Done](Status%20Model/Done.md) on sign-off, release with rollback/monitoring.

**Brownfield rules of thumb:** reverse-engineer before you rewrite; reconcile, don't regenerate; slice big systems; baseline known debt explicitly.


## 9. Handling change (new feature, change request, bug)

All work is a change to a use case. There is no separate "bug mode" command — the kind of work decides what you edit.

1. **Classify by intent.** Would a stakeholder have signed off the old spec knowing what they want now?
   - **Yes → Enhancement** (new/changed behavior). *Work item: Enhancement.*
   - **No, the spec never meant this → Bug** (spec and code disagree). *Work item: Bug.* (Sometimes the spec/test is wrong; then fix the spec.)
2. **Update the specification first.** Change the UC (and, if needed, requirements/vision/glossary/entity model). Record any new ambiguity as `OQ-*`.
3. **Re-run the same steps.** Re-implement and re-test against the updated spec; the agent reconciles existing code/tests in place (update changed expectations, delete scenarios the spec dropped, keep what still holds). No parallel/duplicate implementation.
4. **Re-audit coverage** and confirm status with evidence.

This keeps spec, code, and tests in sync and prevents "fixes" that silently contradict the agreed behavior.


## 10. Guardrails (how you keep it honest)

- **Spec review (deterministic + semantic):** IDs/refs resolve, coverage exists, no weak/ambiguous wording; plus checks for contradictions, missing failure paths, untestable rules, model mismatches. Lint is repeatable and can gate a build.
- **Coverage audit:** matrix over scenario steps, flows, business rules, pre/postconditions vs. code and tests. Read-only; gaps are fixed, not hidden.
- **Traceability:** requirement ↔ UC ↔ BR ↔ test case ↔ test. Renames/removed flows break links loudly.
- **Architecture as executable rules:** architecture decisions/constraints enforced by tests/checks where possible.
- **Decision rights:** define what the agent may decide alone, must ask about, and must never do. Deviations from an ADR are escalated, not assumed.
- **Evidence over claims:** "done" means a passing test run / completed audit / confirmed acceptance — not "looks good".


## 11. Applying this to any tech stack

The methodology is stack-agnostic. To adapt it to your project:

1. **Keep the artifacts the same.** The `docs/` set above does not depend on language or framework.
2. **Define your layers in `docs/architecture/stack.md`.** Name each technical layer (e.g. schema/migration, persistence, domain/service, API, UI, end-to-end), where its code lives, and the command to build/test it. This is the contract the implementation/test steps follow.
3. **Build bottom-up, test at the right layer.** Migrations/schema first, then data access, then domain logic, then interface. Test each UC at the integration layer that proves its real entry point against the real dependencies; add E2E journeys for cross-UC flows.
4. **Record decisions as ADRs.** Especially stack choices and NFR-driven trade-offs; supersede when they change.
5. **Automate where available.** The AIUP project provides open-source agent plugins/skills that drive these steps (and layer plugins for some stacks) for Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, etc. If your stack has no plugin, run the same steps manually with your agent using this guide and your `stack.md` as the anchor.

### Worked examples

See [Examples/](Examples/) for two filled-in doc sets (same requirements, different stacks): [Spring Boot Web App](Examples/Spring%20Boot%20Web%20App/README.md) and [iOS/iPad App](Examples/iOS-iPad%20App/README.md). Each shows the complete `docs/` artifact set plus prompts/agent setup you can copy to start a new project.


## 12. Quick checklists

### Definition of Ready (a use case may be built when)
- [ ] Spec is `Reviewed`/`Approved`, unambiguous, and concrete.
- [ ] No blocking `OQ-*` open.
- [ ] Actors, pre/postconditions, main + alternative flows, and BR-* are defined.
- [ ] Linked requirements/NFRs and (if any) entry layers/contracts are named.

### Definition of Done (a use case is done when)
- [ ] Code implements every scenario/flow/BR in the spec (within architecture/ADRs).
- [ ] Tests cover every scenario/flow/BR and pass; repeatable test data.
- [ ] Coverage audit shows no gaps; traceability links hold.
- [ ] Stakeholder accepted; status set to `Done` with evidence.

### Per-iteration minimum
- [ ] Vision/non-goals still true; open questions triaged.
- [ ] Specs reviewed before building.
- [ ] Working, tested increment demoed; changes fed back into specs.


## 13. Glossary (AIUP terms)

- **AIUP** — AI Unified Process.
- **SDD** — Spec-Driven Development; specs are the source of truth.
- **UC / BR / OQ / TC / ADR** — Use Case / Business Rule / Open Question / Test Case / Architecture Decision Record.
- **FR / NFR** — Functional Requirements / Non-Functional Requirements.
- **Spec-anchored (level 2)** — Specs live with the code for the system's lifetime and are updated on every change.
- **Reconcile** — Update existing code/tests to match a changed spec, in place (not regenerate).
- **Coverage audit** — Evidence matrix mapping spec units to code and tests. 

*This document is the entry point for this vault. Keep it aligned with the official AIUP methodology and adapt the stack-specific details in `docs/architecture/stack.md` per project.*