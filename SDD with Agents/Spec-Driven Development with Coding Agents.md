# Spec-Driven Development with Coding Agents (SDD with Agents)

> High-level notes based on the DeepLearning.AI + JetBrains course "Spec-Driven Development with Coding Agents" (Paul Everitt). This is a learning summary, not an official transcript.


## What it is

**Spec-Driven Development (SDD)** is a disciplined workflow for building software with coding agents. Instead of "vibe coding" (short prompts, hope for the best), you write and maintain **specs** that capture intent, then let the agent implement in small, reviewed steps.

- The **agent is the muscle**; the **spec is the brain**.
- You act as the **architect/supervisor**: define the problem, constraints, and success criteria; review results.
- Specs separate **what/why** (the spec) from **how** (the implementation).


## Why use it

| Problem with ad-hoc agent coding | How SDD helps |
|---|---|
| Large code changes are hard to control | Small spec changes can drive large, controlled code changes |
| Context decays between sessions | Specs persist as the project's memory and reload context |
| Agent guesses intent | Specs define problem, success criteria, constraints, and flows |
| Fast output creates cognitive debt | Small steps + human review keep changes understandable |


## The workflow (high level)

```mermaid
flowchart TD
    A[1. Project Constitution] --> B[2. Plan feature spec]
    B --> C[3. Implement]
    C --> D[4. Validate / human review]
    D --> E{More features?}
    E -- yes --> F[5. Replan]
    F --> B
    E -- no --> G[Deliver / MVP]
```


## Files to create and use

The course demonstrates a small, explicit set of Markdown artifacts (names can vary; the point is the contract).

### Project-level (the "Constitution")

Create these early (in a `specs/` folder in the course example):

| File | What it contains | When to update |
|---|---|---|
| `specs/mission.md` | Why the product exists, vision, audience, scope, tone | When product intent/scope changes |
| `specs/tech-stack.md` (or `stack.md`) | Tech choices, constraints, tools, testing policy | When engineering decisions change |
| `specs/roadmap.md` | Phased/ordered feature list (small steps) | After each feature/replanning |

### Feature-level (per roadmap item)

For each feature, create a feature spec (folder/branch per feature). Typical files:

| File | What it contains | When to use |
|---|---|---|
| `plan.md` | Approach, sequence of work, task groups | Before coding |
| `requirements.md` | Functional/technical requirements, constraints | Before coding; keep in sync |
| `validation.md` (or scorecard) | How to confirm it works (checks/tests/manual steps) | During/after implementation |

### Supporting files

| File | Purpose |
|---|---|
| `README.md` | Project entry point / stakeholder context |
| `CHANGELOG.md` | Human/stakeholder-readable record of merged changes (can be generated via an agent skill) |
| Agent/skill files (optional) | Reusable instructions for repeatable workflows (e.g., changelog, validation) |


## Phase by phase

### 1) Setup
- Prepare an IDE + coding agent + Git repo.
- Keep versioning close; review commands the agent asks to run.

### 2) Constitution (project spec)
- Have a **conversation** with the agent: provide project description/context; ask it to interview you.
- Produce `mission.md`, `tech-stack.md`, `roadmap.md`.
- **Human in the loop:** review, correct gaps, ask the agent to update related docs (keep artifacts consistent).
- Commit the constitution.

### 3) Feature loop (repeat per feature)

| Step | What you do | Output |
|---|---|---|
| **Plan** | Start with fresh agent context. Create/switch to a feature branch. Ask agent to draft plan/requirements/validation for the next roadmap item. Answer clarifying questions. Review and fix spec (not just code). | Feature spec files committed |
| **Implement** | Clear context. Ask agent to implement task groups (all or stepwise). Observe changes. | Code + spec-aligned changes |
| **Validate** | Run app/tests. Review diff at a high level (does it meet spec / work?). Fix gaps by updating spec + code. Use small commits. Optionally ask for a deeper review. | Working, reviewed feature |
| **Merge** | Commit, merge feature branch. Update roadmap/checklist. | Merged increment |

### 4) Replanning (between features)
- Pause before the next feature: "run slow to run fast."
- Update constitution/roadmap/tests/workflow based on what you learned.
- Keep constitution changes traceable (own branch when large).
- Improve the process (e.g., add a changelog skill, testing policy, responsive-design decision).


## How and when Git is used

Git is part of the control mechanism (small, reviewable, reversible steps).

| When | Git action | Why |
|---|---|---|
| Project start | Initialize repo / initial commit | Baseline |
| Constitution ready | Commit constitution specs | Version the project contract |
| Each feature | Create a **separate feature branch** | Isolate changes; clean slate |
| Planning done | Commit feature spec docs | Review spec before code; trace intent |
| Implementation/validation | Small, frequent commits | Reduce cognitive debt; easier review |
| Constitution updates | Separate branch for bigger updates (recommended) | Trace which constitution produced which code |
| Feature complete | Merge feature branch to main | Integrate reviewed increment |
| After merge | Update changelog / roadmap | Communicate progress to humans and agent |

**Practical habits from the course:** start fresh agent context per feature; keep changes manageable; don't merge until validated; prefer updating specs through the agent so related docs stay in sync.


## Brownfield (existing projects)

The same loop works for legacy codebases:
1. Have the agent read the existing code/docs/artifacts.
2. Derive/generate a constitution (mission, tech stack, roadmap) from what exists.
3. Continue with the normal feature loop (plan -> implement -> validate -> replan).


## Automation and portability

- **Agent skills:** package repeatable, project-specific workflows (e.g., generate changelog, run validation steps).
- **Standards/protocols (mentioned):** MCP / agent interoperability concepts help keep workflows portable across agents/editors.
- The workflow is **tool-agnostic** (IDE/agent can vary); specs keep the process portable.


## One-line summary

Write the spec, work in small reviewed feature loops, keep specs and code in sync, and use Git to keep every step traceable.
