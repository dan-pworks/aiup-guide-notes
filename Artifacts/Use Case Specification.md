# Artifact: Use Case Specification (`docs/use_cases/UC-*.md`)

> The unit of implementation, testing, and acceptance. Describes observable behavior, not implementation.

## Purpose
Define exactly how one user goal is fulfilled: actors, trigger, pre/postconditions, main scenario, alternative flows, and business rules. This is what gets built, tested, and accepted.

## When to create / update
- **Greenfield:** during Construction, per use case (drafted by agent, owned by RE/product owner).
- **Brownfield:** reverse-engineer from actual behavior, then correct with domain experts.
- **Update when:** behavior changes (feature/change/bug). The spec changes first; code/tests reconcile to it.

## How to create
1. Name and ID it (`UC-001-<slug>.md`); set status `Draft`. Link the FR/NFR/CON IDs it realizes.
2. Identify primary/secondary actors and the trigger.
3. State preconditions and postconditions (success and failure).
4. Write the **main success scenario** as numbered steps: actor action / system response. Be concrete and observable (name data/fields, not widgets). 
5. For every step that can fail, add an **alternative/exception flow** (referenced by step number). Define recovery/end state.
6. Extract **business rules (BR-*)**: testable, unambiguous statements. Reference them from steps.
7. Log anything unclear as [[Open Questions]] (`OQ-*`); a blocking OQ stops the UC.
8. (Optional) Add `Layers:` (UI/API/Service) when exposed through specific entry points; add `Mockup:`/`API:` references — the spec remains authoritative for behavior/rules/messages.

## Quality checks
- [ ] No blocking OQ; IDs/refs resolve (FR/BR/OQ/entity names).
- [ ] Every failure-capable step has an alternative flow.
- [ ] BRs are testable (clear pass/fail) and not duplicated/conflicting.
- [ ] Uses glossary terms; data matches the [[Entity Model]].
- [ ] Describes behavior, not UI layout/tech internals (unless a contract reference).

## Template
```markdown
# UC-<NNN>: <Verb phrase name>

- Status: Draft | Reviewed | Approved | Implemented | Tested | Done
- Primary actor: <role>
- Secondary actors: <roles/systems, if any>
- Trigger: <what starts this>
- Requirements: <FR-001, FR-002; NFR-... only if this UC must prove it>
- Layers: <UI | API | Service> (optional)
- Mockup: <link/ref> (optional; spec is authoritative)
- API: <openapi.yaml#operationId> (optional; contract is binding)

## Preconditions
- PRE-1: <condition that must hold before start>

## Main success scenario
1. <Actor> <does ...>.
2. System <validates/shows/records ... with concrete data>.
3. <...>
4. System <confirms outcome>.

## Alternative / exception flows
### AF-1: <name> (at step 2)
- Condition: <when this happens>
- Steps:
  1. System <response>.
  2. <Actor/system next action / end state>.

### EF-1: <name> (at step 3)
- Condition: <error/violation>
- Steps:
  1. System <rejects and states reason>.
  2. Use case ends with no change to <state>.

## Business rules
- BR-<NNN>-1: <testable rule>
- BR-<NNN>-2: <testable rule>

## Postconditions
- Success: POST-S-1: <state that holds on success>
- Failure: POST-F-1: <state that holds on failure/no partial side effects>

## Data / notes
- <Key fields, states, or references to [[Entity Model]] / [[Glossary]]>
- Open questions: <OQ-* or none>
```
