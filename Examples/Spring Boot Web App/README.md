# Example: Spring Boot Web App (AIUP)

This example shows how to apply **AI Unified Process (AIUP)** to a small Spring Boot web app. It contains AIUP docs only (no application code/scaffold).

## Requirements (scope)
- Show a homepage with an option to log on using Google or Apple. Each option is a link like: `<logo> Sign up with Google`.
- Once the user has signed up, show the user name and email on the home page.
- Show an error message if sign-up failed.

## AIUP docs in this example

| Artifact            | File                                                                                                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vision              | [docs/vision.md](docs/vision.md)                                                                                                                                                                   |
| Requirements        | [docs/requirements.md](docs/requirements.md)                                                                                                                                                       |
| Glossary            | [docs/glossary.md](docs/glossary.md)                                                                                                                                                               |
| Entity model        | [docs/entity_model.md](docs/entity_model.md)                                                                                                                                                       |
| Stack               | [docs/architecture/stack.md](docs/architecture/stack.md)                                                                                                                                           |
| ADR                 | [docs/architecture/decisions/ADR-001-auth-provider-integration.md](docs/architecture/decisions/ADR-001-auth-provider-integration.md)                                                               |
| Use case diagram    | [docs/use_cases.md](docs/use_cases.md) ([.puml](docs/use_cases.puml))                                                                                                                              |
| Use case specs      | [docs/use_cases/UC-001-view-home-page.md](docs/use_cases/UC-001-view-home-page.md), [docs/use_cases/UC-002-sign-in-with-social-provider.md](docs/use_cases/UC-002-sign-in-with-social-provider.md) |
| Test case           | [docs/test_cases/TC-001-sign-in-and-view-profile.md](docs/test_cases/TC-001-sign-in-and-view-profile.md)                                                                                           |
| Open questions      | [docs/open_questions.md](docs/open_questions.md)                                                                                                                                                   |
| Acceptance protocol | [docs/acceptance/acceptance-protocol.md](docs/acceptance/acceptance-protocol.md)                                                                                                                   |

## How to proceed (AIUP, high level)

```mermaid
flowchart LR
    V[Vision/Reqs] --> M[Model + Stack/ADR]
    M --> U[Use cases]
    U --> I[Implement per UC]
    I --> T[Test per UC]
    T --> A[Accept / Done]
    T -->|gap/change| U
```

1. **Confirm baseline (Phase A):** review [vision](docs/vision.md), [requirements](docs/requirements.md), [entity model](docs/entity_model.md), [stack](docs/architecture/stack.md), and [UC diagram](docs/use_cases.md) ([.puml](docs/use_cases.puml)). Resolve [open questions](docs/open_questions.md). *(Greenfield: create these docs. Brownfield: reverse-engineer them from real behavior first — see below.)*
2. **Build per use case (Phase B):** take [UC-001](docs/use_cases/UC-001-view-home-page.md) then [UC-002](docs/use_cases/UC-002-sign-in-with-social-provider.md). For each: set status (Draft→Reviewed→Approved), implement bottom-up, test, run coverage audit.
3. **Accept (Phase C):** execute [TC-001](docs/test_cases/TC-001-sign-in-and-view-profile.md), record [acceptance](docs/acceptance/acceptance-protocol.md), mark Done.


## How to read this example

Each file maps to an AIUP phase and to the traceability chain:

| Phase | What to look at | Purpose |
|---|---|---|
| A — Baseline | [vision](docs/vision.md), [requirements](docs/requirements.md), [glossary](docs/glossary.md), [entity model](docs/entity_model.md), [stack](docs/architecture/stack.md), [ADR](docs/architecture/decisions/ADR-001-auth-provider-integration.md), [use case diagram](docs/use_cases.md) ([.puml](docs/use_cases.puml)) | Agree scope, domain, and architecture before code |
| B — Construction | [UC-001](docs/use_cases/UC-001-view-home-page.md), [UC-002](docs/use_cases/UC-002-sign-in-with-social-provider.md), [open questions](docs/open_questions.md) | Build one UC at a time (spec → implement → test → audit) |
| C — Transition | [TC-001](docs/test_cases/TC-001-sign-in-and-view-profile.md), [acceptance](docs/acceptance/acceptance-protocol.md) | Prove end-to-end journeys and record acceptance |

Traceability: `FR/NFR` (requirements) → `UC` (spec) → `BR` (rules) → test/TC → acceptance. Status gates: [Draft](../../Status%20Model/Draft.md) → [Reviewed](../../Status%20Model/Reviewed.md) → [Approved](../../Status%20Model/Approved.md) → [Implemented](../../Status%20Model/Implemented.md) → [Tested](../../Status%20Model/Tested.md) → [Done](../../Status%20Model/Done.md) (humans own the gates).

## Use this for your own project (greenfield)

1. **Copy the skeleton.** Copy this `docs/` folder into a new repo and keep the same file names/IDs.
2. **Write the vision (human).** Edit `docs/vision.md` (problem, users, goals, non-goals).
3. **Draft baseline with AI, then review.** Use the prompts below; a person reviews every artifact and resolves/records `OQ-*`.
4. **Work UC by UC.** For each UC: Draft → Reviewed → Approved → implement bottom-up per `stack.md` → test → coverage audit → Done on acceptance.

### Prompts to produce the docs (copy/paste)

- **Draft baseline from vision:**
  > Read `docs/vision.md`. Draft `docs/requirements.md` (FR/NFR/CON with IDs), `docs/glossary.md`, `docs/entity_model.md`, and a use case diagram (`docs/use_cases.puml` and/or `docs/use_cases.md`) listing actors and UC IDs. Do not guess missing behavior — record gaps as `OQ-*` in `docs/open_questions.md`. Keep it technology-agnostic.
- **Draft a use case spec:**
  > Read `docs/vision.md`, `docs/requirements.md`, `docs/entity_model.md`, and `docs/glossary.md`. Draft `docs/use_cases/UC-00X-<slug>.md` for <goal/FR>. Include actors, trigger, pre/postconditions, numbered main scenario, alternative/exception flows for every failure, and testable `BR-*`. Do not guess; add `OQ-*` for ambiguities.
- **Review a spec for gaps:**
  > Review `docs/use_cases/UC-00X-*.md` against `docs/requirements.md`, `docs/entity_model.md`, and `docs/glossary.md`. List contradictions, missing failure paths, untestable rules, and broken IDs. Do not fix code — propose spec fixes and `OQ-*` entries.

## If this were a brownfield (existing) project

Start with the same `docs/` shape, but **produce it by reverse-engineering real behavior** (don't guess, don't rewrite):

1. Inventory modules/entry points/data stores and pick one slice.
2. Reverse-engineer `vision/requirements/glossary/entity_model/stack/UCs` to reflect *actual* behavior; mark unknowns as `OQ-*` and confirm with domain experts.
3. Baseline and add traceability/guardrail tests.
4. Evolve spec-first per change: update the UC spec first, then reconcile code/tests in place (never regenerate a working module).

See [Phase A - Reverse-Engineer Baseline](../../Brownfield%20Workflow/Phase%20A%20-%20Inventory%20and%20Baseline/Phase%20A%20-%20Reverse-Engineer%20Baseline.md) and [Phase B - Spec-First Evolution](../../Brownfield%20Workflow/Phase%20B%20-%20Evolve%20Spec-First/Phase%20B%20-%20Spec-First%20Evolution.md).

## Definition of Ready / Done (reminder)

- **Ready to build a UC:** spec Reviewed/Approved, no blocking `OQ-*`, actors/pre/post/flows/BRs defined, requirements linked.
- **Done:** every flow/BR implemented and tested, coverage audit clean, stakeholder accepted (evidence recorded).

Full checklist: [AI Unified Process - SDD Guide.md](../../AI%20Unified%20Process%20-%20SDD%20Guide.md#12-quick-checklists).
## Next steps to implement (Spring Boot)

### 1) Initialize project (scaffold)
Use Spring Initializr (start.spring.io) or IDE wizard. Suggested deps: Spring Web, Thymeleaf (or your view), Spring Security, OAuth2 Client, Test.

Suggested structure:
```text
spring-social-login/
├── docs/                      # copy this example's docs here
├── AGENTS.md                  # agent instructions (see below)
├── pom.xml (or build.gradle)
├── src/
│   ├── main/
│   │   ├── java/.../
│   │   │   ├── config/        # security/oauth config
│   │   │   ├── home/          # home controller/view model
│   │   │   └── user/          # authenticated user mapping
│   │   └── resources/
│   │       ├── templates/     # home page
│   │       ├── static/
│   │       └── application.yml
│   └── test/java/.../
└── .github/                   # Copilot instructions/prompts (optional)
```

### 2) Configure & build
- Register OAuth apps in Google/Apple; set client IDs/secrets as env vars (never commit secrets).
- Run: `./mvnw spring-boot:run` (or `./gradlew bootRun`).
- Test: `./mvnw test`.

### 3) Git + AIUP workflow
```bash
git init
git add .
git commit -m "docs: add AIUP baseline"
# per use case:
git checkout -b uc-002-social-sign-in
# implement + test, then:
git commit -m "feat(UC-002): sign in with social provider"
```
Commit the `docs/` specs with the code. When behavior changes, update the UC spec first, then reconcile code/tests (see [AIUP guide](../../AI%20Unified%20Process%20-%20SDD%20Guide.md)).

## Prompts, skills, and agent instructions

Use the `docs/` artifacts as the context for every prompt. Keep prompts small and spec-referenced.

### Recommended agent instruction file (AGENTS.md / equivalent)
Create `AGENTS.md` at repo root so agents follow AIUP:

```md
# AGENTS.md
## Project
Spring Boot web app. Source of truth: docs/ (vision, requirements, use_cases, architecture).

## Rules
- Read the relevant UC spec in docs/use_cases before changing code.
- Do not guess missing behavior; add OQ to docs/open_questions.md.
- Implement bottom-up per docs/architecture/stack.md.
- Carry UC/BR IDs into tests.
- Update spec first when behavior changes.
```

### Tool setup

| Tool | Project instructions | Prompts / skills |
|---|---|---|
| Claude (Claude Code) | Add `CLAUDE.md` (or `AGENTS.md`) with the rules above. | Put reusable prompts as skills/commands (e.g. `.claude/skills/` or project commands). Example: a "implement-uc" skill that reads `docs/use_cases/UC-*.md` and `docs/architecture/stack.md`. |
| Codex | Add `AGENTS.md` at repo root (Codex reads it). | Add reusable skills under `.agents/skills/<name>/SKILL.md` (or your Codex skills location). Invoke by naming the skill / prompt. |
| GitHub Copilot | Add `.github/copilot-instructions.md` (and optionally `AGENTS.md`). | Prompts: `.github/prompts/*.prompt.md`. Skills/instructions: `.github/instructions/*.instructions.md` or `.github/skills/`. |
| OpenCode | Add `AGENTS.md` at repo root. | Use project config (`opencode.json` / `.opencode/`) and reusable prompt/skill files per your setup; keep the same AIUP rules. |

### Example prompts (reuse per UC)
- **Spec review:** "Read docs/use_cases/UC-002-sign-in-with-social-provider.md and docs/requirements.md. List ambiguities, missing failure paths, and test cases. Do not write code."
- **Implement:** "Implement UC-002 per docs/use_cases/UC-002-sign-in-with-social-provider.md and docs/architecture/stack.md. Keep changes minimal; follow existing structure; carry UC-002/BR IDs in tests."
- **Tests:** "Write tests for UC-002 covering main scenario, AF-1 (provider denied/cancelled), and AF-2 (provider error). Use the spec as the oracle."
- **Coverage audit:** "Build a coverage matrix for UC-002: scenario/flow/BR vs code vs test. Report gaps only."

### Skill example (structure)
```text
.agents/skills/implement-uc/SKILL.md   # or .claude/skills/implement-uc/SKILL.md
```
Skill content should instruct the agent to: read the UC spec + stack + entity model, confirm no blocking OQ, implement bottom-up, add tests, and report coverage. 

> Tip: keep one AI session per step/UC and point it at the relevant `docs/` files.

> Note: prompt/skill folder locations are tool-specific and may change; confirm against your tool's current docs.