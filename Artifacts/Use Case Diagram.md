# Artifact: Use Case Diagram (`docs/use_cases.puml`)

> The map of actors and the system behaviors they can trigger.

## Purpose
Show actors and use cases and their relationships at a glance. It validates coverage (requirements ↔ use cases) and keeps the scope of the system visible.

## When to create / update
- **Greenfield:** after the requirements catalog (Elaboration).
- **Brownfield:** reverse-engineer from entry points/permissions/actual behavior.
- **Update when:** an actor or use case is added/removed/renamed. Keep IDs stable.

## How to create
1. List actors (human roles and external systems) from the vision/requirements.
2. Add a use case per user-goal capability; name it as a verb phrase (`Search catalog`). Assign a stable ID (`UC-001`) that matches the spec filename.
3. Connect actors to the use cases they can trigger. Use `<<include>>`/`<<extend>>` sparingly and only when it clarifies.
4. Verify coverage: every FR maps to ≥1 UC; every UC traces to ≥1 FR; no out-of-scope UC.
5. Store as PlantUML (`.puml`) so it's diffable and renderable.

## Quality checks
- [ ] Actor names match the glossary/vision.
- [ ] Every UC ID here has a corresponding `docs/use_cases/UC-*.md` spec.
- [ ] Names/IDs match exactly across diagram, specs, and tests.
- [ ] No system-internal steps modeled as use cases (keep user-goal level).

## Template
```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Member" as member
actor "Librarian" as librarian

rectangle "<System name>" {
  usecase "UC-001 Search catalog" as UC001
  usecase "UC-002 Borrow book" as UC002
  usecase "UC-003 Return book" as UC003
  usecase "UC-004 Manage members" as UC004
}

member --> UC001
member --> UC002
member --> UC003
librarian --> UC001
librarian --> UC004

' Use relationships sparingly:
' UC002 ..> UC001 : <<include>>

@enduml
```

**Naming rule:** the diagram label, the spec filename, and the test reference all use the same ID (`UC-001`). Keep the text name identical too.
