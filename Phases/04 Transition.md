# Phase: Transition

> Prove it works for real users and hand it over with confidence.

## Purpose
Move a tested increment into real use. Transition validates the system against business expectations (acceptance), prepares users and operators, and produces the release artifacts. It confirms the software meets the agreed specs — not just that tests pass.

## Entry criteria
- Construction increment ready: in-scope UCs `Implemented`/`Tested`, coverage audits clean, tests passing.
- [[../Artifacts/Test Case|Test Cases]] for the critical end-to-end journeys defined.

## Key activities
- Run end-to-end/journey tests across chained use cases (TC-*) in a production-like environment.
- Execute user acceptance with stakeholders; record results in an acceptance protocol.
- Resolve failures by a conscious choice: fix code or fix the spec (then reconcile) — never hide a mismatch.
- Finalize user guide and release notes derived from the specs/status (not commit logs).
- Prepare operational readiness (deploy, migration, rollback, monitoring, support handover).
- Confirm UCs as `Done` only with passing acceptance and owner sign-off.

## Artifacts produced / updated
| Artifact | Role in this phase | Required |
|---|---|---|
| [[../Artifacts/Test Case\|Test Case]] (`docs/test_cases/TC-*.md`) | End-to-end journeys executed for acceptance/regression. | Yes |
| [[../Artifacts/Acceptance Protocol\|Acceptance Protocol]] (`docs/acceptance/`) | Evidence of UAT: result, tester, date, disposition. | Yes |
| User guide (`docs/user_guide/`) | Actor-oriented tasks from accepted UCs (glossary terms). | Yes (per release) |
| Release notes (`docs/release-notes.md`) | What reached Done/changed/obsolete; requirements verified. | Yes (per release) |
| [[../Artifacts/Use Case Specification\|Use Case Specification]] / [[../Artifacts/Requirements Catalog\|Requirements Catalog]] | Status updated to Done/Verified based on evidence. | Update |
| [[../Artifacts/Open Questions\|Open Questions]] (`docs/open_questions.md`) | Any remaining items triaged (defer/fix). | As needed |

## Workflow
```mermaid
flowchart TD
    A[Tested increment] --> B[Run E2E / journey tests TC-*]
    B --> C{E2E pass?}
    C -- no --> D[Fix code or fix spec -> reconcile]
    D --> B
    C -- yes --> E[UAT with stakeholders]
    E --> F[Record Acceptance Protocol]
    F --> G{Accepted?}
    G -- no, defect --> H[Classify: code bug or spec change]
    H --> D
    G -- yes --> I[Mark UCs Done; update requirement status]
    I --> J[Write user guide & release notes]
    J --> K[Operational readiness: deploy/migrate/monitor]
    K --> L[Release & handover]
    L --> M[Feedback -> next iteration Inception/Construction]
```

## Exit criteria (gate)
- [ ] In-scope TC-* pass; acceptance protocol recorded with tester/date.
- [ ] All in-scope UCs accepted and marked `Done` with owner sign-off.
- [ ] Release notes and user guide published for the release.
- [ ] Deployment/migration/rollback verified; monitoring/support in place.
- [ ] Open defects/risks triaged with owners (none blocking release).

## Common pitfalls
- Treating passing unit tests as acceptance (UAT is business evidence).
- Marking Done without recorded acceptance.
- Writing release notes from commits instead of delivered/accepted behavior.
- "Big bang" transition — prefer small, frequent increments. 

**Next:** feedback and new needs re-enter at [[01 Inception]] (new scope) or [[03 Construction]] (spec change to an existing UC).