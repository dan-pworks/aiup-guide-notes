# Artifact: Vision (`docs/vision.md`)

> The source of truth for scope and intent. Everything downstream is derived from it.

## Purpose
State why the product exists, who it serves, what it must achieve, and what it will **not** do. The vision anchors requirements, prevents scope creep, and gives the agent/humans a stable reference when trade-offs appear.

## When to create / update
- **Greenfield:** first artifact, before requirements. Written/reviewed by a human (product owner / domain lead).
- **Brownfield:** reverse-engineer the system's current purpose from code/docs/stakeholders, then confirm it.
- **Update when:** product goals, target users, or scope boundaries change. Record non-goal changes explicitly.

## How to create
1. Interview stakeholders / gather the brief. Capture the real problem, not a solution.
2. Name the target users/actors (roles, not persons).
3. Define 3–7 measurable goals and the explicit **non-goals** (out of scope).
4. Note key constraints and assumptions that shape scope (regulatory, platform, timeline).
5. Keep it to ~1 page. If it's getting long, detail belongs in requirements.

## Quality checks
- [ ] Problem, users, goals, and non-goals are explicit.
- [ ] Non-goals rule out tempting but out-of-scope features.
- [ ] Goals are observable/measurable enough to verify later.
- [ ] A new team member can tell what the system is and is not.
- [ ] Consistent with the requirements catalog (no orphan goals, no surprise scope).

## Template
```markdown
# Vision — <Product name>

## Problem
<What problem exists today? Who feels it? What is the cost of not solving it?>

## Target users / actors
- <Role>: <need/context>
- <Role>: <need/context>

## Goals
- G-1: <observable outcome>
- G-2: <observable outcome>

## Non-goals (out of scope)
- <Explicitly excluded capability/concern>
- <Explicitly excluded capability/concern>

## Key constraints & assumptions
- <Constraint/assumption> (e.g. regulatory, platform, data residency, timeline)

## Success measures
- <How we know the goals were met>
```
