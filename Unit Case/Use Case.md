# Use Case (the unit of work)

> In AIUP, a system use case is the contract for behavior: it is what gets specified, built, tested, and accepted.

## What a use case is (in AIUP)
A **system use case** describes one observable goal an actor achieves by interacting with the system. It captures *what* the system must do (behavior), not *how* it is implemented.

- **Unit of delivery:** one UC = one vertical, testable slice.
- **Unit of traceability:** links requirements (FR/NFR/CON) to business rules (BR), code, tests, and acceptance.
- **Unit of status:** a UC moves through Draft → Reviewed → Approved → Implemented → Tested → Done (see main guide).
- **Spec-anchored:** the spec lives in `docs/use_cases/UC-*.md` for the life of the system; code/tests are reconciled to it when it changes.

## How a use case is determined
Use this decision flow when splitting requirements into use cases:

```mermaid
flowchart TD
    A[Requirement / user goal] --> B{Is it one actor goal with one observable outcome?}
    B -- yes --> C[Define one Use Case]
    B -- no, multiple goals --> D[Split into separate UCs]
    B -- no, internal step --> E[Make it a step inside the owning UC]
    C --> F{Name as verb phrase + assign UC ID}
    F --> G[Confirm: traces to >=1 FR and an actor in the diagram]
```

**Rules of thumb**
- **One goal, one UC.** "Search catalog" and "Borrow book" are separate goals → separate UCs.
- **Keep UCs disjoint.** A step belongs to one UC; don't duplicate flows across UCs.
- **Chain, don't merge.** UCs connect through data/state: one UC's postcondition satisfies the next UC's precondition. Model end-to-end journeys as [Test Case](../Artifacts/Test%20Case.md) / business process, not as a mega-UC.
- **Name clearly.** `UC-<NNN> <verb phrase>` (e.g. `UC-002 Borrow book`), same ID in diagram, spec filename, code/tests.
- **Right level.** User-goal level (not "click button", not "run the whole business").

## What must be documented
| Element | What to write | Why |
|---|---|---|
| ID, name, status | `UC-NNN` + verb phrase + status | Identity and lifecycle |
| Requirements | Linked `FR/NFR/CON` IDs | Traceability |
| Actors & trigger | Primary/secondary actor, what starts it | Who/when |
| Preconditions | What must already hold | Safe start |
| Main success scenario | Numbered steps: actor action / system response (concrete, observable data) | The happy path |
| Alternative/exception flows | Per failure-capable step: condition + steps + end state | No guessed error handling |
| Business rules (BR-*) | Testable pass/fail rules referenced by steps | Enforceable logic |
| Postconditions | Success and failure state | Verifiable outcome / handover |
| (Optional) Layers/Mockup/API | Entry layers or binding contracts; spec stays authoritative | Implementation boundary |

## Simple example

**UC-002: Borrow book** (summary)

| Field | Value |
|---|---|
| Primary actor | Member |
| Trigger | Member chooses to borrow an available book |
| Requirements | FR-002, NFR-003 (response < 2s) |
| Preconditions | Member is signed in; member has no overdue loans |

**Main success scenario**
1. Member selects an available book to borrow.
2. System verifies the member has no overdue loans (BR-002-1) and the book has an available copy (BR-002-2).
3. System records a loan for the member and the book with the borrow date = today.
4. System confirms the loan and shows the due date.

**Alternative flows**
- **AF-1 (step 2): member has overdue loans** — System rejects the borrow and shows the overdue-loan reason. No loan is created.
- **AF-2 (step 2): no available copy** — System rejects the borrow and shows that no copy is available. No loan is created.

**Business rules**
- BR-002-1: A member with one or more overdue loans cannot borrow.
- BR-002-2: A book can be borrowed only when `available_copies > 0`.

**Postconditions**
- Success: A loan exists for the member+book with `borrowed_at=today` and `returned_at=null`; available copies decreased by 1.
- Failure: No loan is created; no copy count changes.

> Note the style: concrete data and observable outcomes, no UI widget names ("click the blue button"). That keeps the spec testable and stack-agnostic.

## Use case template (copy into a new note)

Copy this into `docs/use_cases/UC-<NNN>-<slug>.md` (or a vault note) and fill it in:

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
- <Key fields, states, or references to Entity Model / Glossary>
- Open questions: <OQ-* or none>
```

## Definition of Ready / Done (quick check)
- **Ready to build:** Reviewed/Approved, no blocking OQ, actors/pre/post/flows/BRs defined, requirements linked.
- **Done:** every flow/BR implemented and tested, coverage audit clean, stakeholder accepted.

See also: [[../Artifacts/Use Case Specification|Use Case Specification]] (artifact guide) · [[../Artifacts/Test Case|Test Case]] · [[../Artifacts/Open Questions|Open Questions]] · [[../AI Unified Process - SDD Guide|AI Unified Process - SDD Guide]].
