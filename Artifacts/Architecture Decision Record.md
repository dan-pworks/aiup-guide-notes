# Artifact: Architecture Decision Record (`docs/architecture/decisions/ADR-*.md`)

> A small, durable record of a significant technical decision and its why.

## Purpose
Capture decisions that shape the system (structure, stack, integration, security, quality trade-offs) so future humans/agents know what was decided, why, and which NFRs/constraints it serves. Prevents re-litigating and makes deviations visible.

## When to create / update
- **Greenfield:** during Elaboration and whenever a significant decision is made.
- **Brownfield:** record key decisions already in force (baseline) so they are explicit.
- **Update when:** a decision is replaced — **supersede** it with a new ADR (link both ways). Never rewrite history.

## How to create
1. Create one ADR per significant decision (small and focused). Number sequentially (`ADR-001-...`).
2. State the context and the NFRs/constraints driving it.
3. List the real options considered and the decision.
4. Record consequences/trade-offs (what gets easier/harder) and follow-ups.
5. Link to related requirements (`NFR-*`/`CON-*`), use cases, and other ADRs.

## Quality checks
- [ ] Context explains *why now* and cites NFRs/constraints.
- [ ] Options and trade-offs are honest (not just the winner).
- [ ] Decision is specific and actionable.
- [ ] Status is clear; superseded ADRs point to their replacement.
- [ ] An agent can tell what it must not deviate from without asking.

## Template
```markdown
# ADR-<NNN>: <Short decision title>

- Status: Proposed | Accepted | Superseded by ADR-<NNN> | Deprecated
- Date: YYYY-MM-DD
- Deciders: <names/roles>
- Related: <NFR-*/CON-*/UC-*/ADR-*>

## Context
<What problem/force requires a decision? What NFRs/constraints apply?>

## Options considered
1. <Option A> — <pros/cons>
2. <Option B> — <pros/cons>
3. <Option C> — <pros/cons>

## Decision
<The option chosen and the decisive reason.>

## Consequences
- Positive: <...>
- Negative / trade-offs: <...>
- Follow-ups: <...>

## Compliance / notes
<How to verify this is respected; what would require revisiting this decision>
```
