# Artifact: Glossary (`docs/glossary.md`)

> The shared language of the domain. One term, one meaning.

## Purpose
Define the domain terms used across vision, requirements, use cases, tests, and code so humans and agents use the same words for the same concepts (and avoid synonyms that cause drift).

## When to create / update
- **Greenfield:** created alongside the requirements catalog; grows as the domain is modeled.
- **Brownfield:** extract from code, DB, UI labels, and stakeholder language; reconcile conflicts.
- **Update when:** a new domain concept appears or a term's meaning is clarified. Prefer updating the glossary over introducing a synonym.

## How to create
1. Collect nouns/verbs from the vision and requirements (actors, entities, states, actions).
2. Define each term in plain domain language (not implementation). Note synonyms to avoid.
3. Align terms with the entity model and use case wording; the same name should mean the same thing everywhere.
4. Keep entries short and unambiguous; flag contested meanings as [[Open Questions]].

## Quality checks
- [ ] Terms used in specs/tests appear here.
- [ ] No two terms define the same concept (synonyms listed as "avoid / use X").
- [ ] Definitions are domain-focused, not technical.
- [ ] Names match the entity model and use case text.

## Template
```markdown
# Glossary — <Product name>

| Term | Definition | Synonyms to avoid | Notes |
|---|---|---|---|
| <Term> | <Clear domain definition> | <do not use: ...> | <related UC/entity> |
| <Term> | <Definition> | | |

## Naming conventions
- <e.g. "Member" = a registered library user; "User" = authentication account>
- <Case/pluralization rules if relevant>
```
