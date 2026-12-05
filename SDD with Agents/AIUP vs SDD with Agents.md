# AIUP vs SDD with Agents (Comparison)

This note compares **AI Unified Process (AIUP)** (as documented in this vault) with the **Spec-Driven Development with Coding Agents** workflow taught in the DeepLearning.AI + JetBrains course (Paul Everitt).

> Goal: understand both methodologies and when to use which. This is a high-level, practical comparison (not an official position).


## High-level analysis

Both are **spec-driven** and **human-in-the-loop**: the human defines intent, the AI helps produce artifacts/code, and work is reviewed before it becomes "done". 

- **AIUP** is a fuller **software process** (Inception -> Elaboration -> Construction -> Transition) with explicit **phases, artifacts, statuses, and traceability**. It is designed to scale from a single feature to a whole product and to work for greenfield and brownfield.
- **SDD with Agents** is a lightweight **agent-coding operating loop** centered on a **project constitution + per-feature spec + Git-reviewed implementation loop**. It is optimized for day-to-day work with a coding agent and for keeping context/cognitive load under control.

They are compatible: you can run AIUP's process and use the SDD-with-agents loop as the *micro-workflow* inside AIUP Construction.


## Side-by-side

| Aspect                | AIUP (this vault)                                                          | SDD with Agents (video)                                                      |
| --------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Core idea             | Unified process adapted for AI: specs drive the whole lifecycle            | Specs drive an agent through a repeatable feature loop                       |
| Primary unit of work  | Use case / feature with full artifact trail                                | Feature / roadmap item with a feature spec                                   |
| Structure             | 4 phases + workflows (A/B/C)                                               | Constitution + plan/implement/validate/replan loop                           |
| Key starting artifact | Vision, requirements, glossary, entity model, architecture, use-case model | Constitution: `mission`, `tech stack`, `roadmap`                             |
| Per-feature artifacts | Use-case spec, test case, acceptance record, status                        | Feature `plan`, `requirements`, `validation` (names may vary)                |
| Traceability          | Explicit (UC -> test -> acceptance -> status)                              | Practical traceability via specs + Git commits/branches + changelog          |
| Human role            | Reviews/approves artifacts; owns decisions                                 | Architect/supervisor; reviews diffs and validates behavior                   |
| Git usage             | Recommended for versioning/review/audit trail (process-level)              | Central to the loop: feature branches, small commits, merge after validation |
| Brownfield            | Dedicated Phase A inventory/reverse-engineer baseline                      | Agent derives constitution from existing code/docs, then same loop           |
| Automation            | Prompts/skills/agent instructions (tool-agnostic)                          | Agent skills for repeatable workflows (changelog, validation, etc.)          |
| Tooling stance        | Tool-agnostic; can map to Claude/Codex/Copilot/OpenCode                    | Tool-agnostic; emphasizes portable specs/skills across agents/editors        |
| "Done"                | Status-driven (Draft->Reviewed->Approved->Implemented->Tested->Done)       | Feature validated/reviewed and merged; roadmap updated                       |


## Flow comparison

```mermaid
flowchart LR
    subgraph AIUP[AIUP lifecycle]
        I[Inception] --> E[Elaboration]
        E --> C[Construction per use case]
        C --> T[Transition]
        C --> C
    end
    subgraph SDDA[SDD with Agents loop]
        K[Constitution] --> P[Plan feature spec]
        P --> IM[Implement]
        IM --> V[Validate]
        V --> R[Replan]
        R --> P
    end
```


## Differences

| Topic | AIUP | SDD with Agents |
|---|---|---|
| Scope | Whole delivery process, including release/handover | Mainly planning+building loop with coding agents |
| Formality | More artifacts and explicit statuses | Minimal artifact set, lightweight |
| Requirements model | Use cases, entity model, glossary, NFRs, acceptance protocol | Roadmap + feature requirements/validation; less formal domain modeling |
| Architecture | Explicit architecture/stack + ADRs | Tech stack in constitution; architecture emerges/recorded as decisions |
| Quality gate | Review/approve/test statuses and acceptance records | Human review, tests/checks, validation scorecard, merge discipline |
| Risk/control | Controls scope/traceability across team and lifecycle | Controls context decay and cognitive debt during agent sessions |
| Learning curve | Higher (more concepts) | Lower (easy to start) |


## Pros and cons

### AIUP
**Pros**
- Strong traceability: why -> what -> how -> tested -> accepted.
- Handles greenfield and brownfield explicitly.
- Scales to teams, multiple use cases, and regulated/complex work.
- Clear "definition of done" via status model.

**Cons**
- More upfront structure/docs than a tiny task needs.
- Can feel heavy if you only need a quick feature loop.
- Requires discipline to keep artifacts/statuses current.

### SDD with Agents
**Pros**
- Very practical for real agent coding sessions.
- Small steps + fresh context reduce confusion and cognitive debt.
- Git-centric: easy to review, revert, and audit.
- Easy to adopt incrementally (start with constitution + one feature spec).

**Cons**
- Less explicit about full lifecycle concerns (formal acceptance, handover, cross-use-case traceability).
- Can under-specify domain/architecture unless you add those artifacts.
- "MVP in one go" works only when constitution/spec quality is high.


## When to use which

| Situation | Prefer |
|---|---|
| Learning/teaching full SDD lifecycle | AIUP |
| Small-to-medium feature work with a coding agent | SDD with Agents |
| Complex domain, multiple stakeholders, audit trail needed | AIUP |
| Existing codebase, need safe incremental change | Both (AIUP brownfield baseline + SDD loop) |
| Solo dev wanting lightweight discipline | SDD with Agents, borrow AIUP statuses/templates as needed |


## Practical combination (recommended)

1. Use **AIUP** to define the baseline: vision, requirements, use cases, architecture, statuses.

2. For each AIUP use case, run the **SDD with Agents** loop:
   - Plan feature spec (plan/requirements/validation) on a branch,
   - Implement in small commits,
   - Validate/review,
   - Merge and update AIUP status/test/acceptance artifacts.

3. Use replanning to feed learnings back into AIUP artifacts (roadmap, ADRs, requirements).

This gives AIUP's traceability with SDD-with-agents' day-to-day agent discipline.
