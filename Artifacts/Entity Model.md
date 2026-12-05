# Artifact: Entity Model (`docs/entity_model.md`)

> The domain structure the system's behavior rests on.

## Purpose
Describe the domain entities, their attributes/rules, and relationships (cardinalities). It grounds use cases and data design in a shared model and keeps data rules consistent.

## When to create / update
- **Greenfield:** after requirements, before/alongside use case specs (Elaboration).
- **Brownfield:** reverse-engineer from the schema/code, then validate with domain experts.
- **Update when:** a use case introduces/changes domain data or rules. Keep it aligned with specs and migrations.

## How to create
1. Identify entities from requirements/glossary (nouns with identity and lifecycle).
2. For each entity, define attributes with type, required/optional, constraints (length, range, format, uniqueness), and defaults.
3. Model relationships and cardinalities; name them from the domain perspective.
4. Draw a Mermaid ER diagram for the overview; keep per-entity tables for detail.
5. Mark external/boundary entities you don't own (e.g. identity provider) so they aren't re-modeled.
6. Validate: every data element referenced by use cases exists here; rules here match UC business rules.

## Quality checks
- [ ] Entities/attributes use glossary names.
- [ ] Every attribute has type + key constraints; required/unique rules are explicit.
- [ ] Relationships show cardinality and optionality.
- [ ] No implementation-only fields (DB internals) unless noted as such; domain meaning is clear.
- [ ] Matches use case specs and actual schema/migrations.

## Template
```markdown
# Entity Model — <Product name>

## Overview (ER diagram)
```mermaid
erDiagram
    MEMBER ||--o{ LOAN : places
    BOOK ||--o{ LOAN : "is borrowed in"
    MEMBER {
        uuid id PK
        string name
        string email UK
    }
    BOOK {
        uuid id PK
        string title
        string isbn UK
    }
    LOAN {
        uuid id PK
        uuid member_id FK
        uuid book_id FK
        date borrowed_at
        date returned_at
    }
```

## Entities

### <EntityName>
Description: <what this represents in the domain>

| Attribute | Type | Required | Constraints / rules | Notes |
|---|---|---|---|---|
| id | UUID | yes | PK | |
| <name> | string(100) | yes | trimmed, non-empty | |
| <email> | string(254) | yes | unique, valid email | |

Relationships:
- <EntityName> 1 — 0..* <Other> (<meaning>)

## External / boundary entities (not owned)
- <Entity>: <source/system, what we reference>
```
