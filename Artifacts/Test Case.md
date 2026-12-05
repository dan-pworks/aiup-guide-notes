# Artifact: Test Case (`docs/test_cases/TC-*.md`)

> An end-to-end journey that proves use cases work together across a real business flow.

## Purpose
Define an end-to-end scenario that chains several use cases in order, verifying data handover and the final outcome across actor roles. Test cases complement per-use-case tests (which cover a single UC's flows/rules in isolation).

## When to create / update
- **Greenfield:** during Construction/Transition once the involved UCs are specified/implemented; often derived from a business process.
- **Brownfield:** capture critical existing journeys to protect behavior before/while changing it.
- **Update when:** the underlying process or any linked UC changes.

## How to create
1. Identify a business journey (a path from a start to an end state). Model the business process (BPMN) if the flow crosses roles/systems; one activity maps to one UC.
2. Assign an ID (`TC-001`) and list the linked UCs in execution order.
3. Define preconditions/test data and the actors/roles involved.
4. Write steps as UC-chained actions: each step references the UC and states the concrete input and expected observable result. The postcondition of one step satisfies the precondition of the next.
5. Cover happy path and the important alternative paths (one test case per meaningful path).
6. Keep it technology-agnostic in wording; it becomes the basis for automated E2E tests and manual acceptance.

## Quality checks
- [ ] References valid UC IDs; order matches the real process.
- [ ] Each step has concrete data and an observable expected result.
- [ ] Data handover between steps is explicit (no magic state).
- [ ] Covers at least the main happy path; key alternate paths have their own TC.
- [ ] Independent/repeatable with defined test data.

## Template
```markdown
# TC-<NNN>: <Journey name>

- Status: Draft | Ready | Automated | Passed | Failed
- Related use cases: <UC-001, UC-002, UC-003> (in order)
- Related process: <BP-001, if any>
- Priority: High | Medium | Low

## Objective
<What business outcome this journey proves end-to-end.>

## Actors / roles
- <Role> (executes UC-001, UC-003)
- <Role> (executes UC-002)

## Preconditions / test data
- PRE-1: <starting state / seeded data>
- Data: <concrete values used>

## Steps
| # | Use case | Actor action (concrete) | Expected result (observable) |
|---|---|---|---|
| 1 | UC-001 | <action with data> | <system response / state> |
| 2 | UC-002 | <action with data from step 1> | <response / state> |
| 3 | UC-003 | <action> | <final outcome> |

## Postconditions
- POST-1: <end state that must hold>

## Alternative paths
- <TC-001a or separate TC>: <which branch and how it differs>

## Notes
- Open questions: <OQ-* or none>
```
