# Artifact: Stack File (`docs/architecture/stack.md`)

> The contract that tells humans and agents how this system is built and tested, layer by layer.

## Purpose
Record the technical layers of the project, where each layer's code lives, and how to build/test it. It makes the architecture explicit so implementation follows it (and agents don't guess the stack). It is stack-agnostic in form — the content is specific to your project.

## When to create / update
- **Greenfield:** during Elaboration, before first implementation.
- **Brownfield:** detect from build files/source layout and confirm; read any existing architecture doc (arc42/C4/etc.) as input but don't overwrite it.
- **Update when:** a layer, tool, module layout, or build/test command changes.

## How to create
1. List the technical layers bottom-up (e.g. migration/schema, persistence, domain/service, API, UI, end-to-end). Only include layers the project actually has.
2. For each layer: the technology, the code location, and the build/test command. Note the integration layer used to test each entry point.
3. Record module/layout conventions and any cross-cutting rules (e.g. where validation lives, transaction boundaries).
4. If using AIUP tooling, map layers to the skills/plugins that build/test them; if not, the commands and conventions are enough.
5. Link to ADRs for key stack choices.

## Quality checks
- [ ] Every real layer is listed with location + build/test command.
- [ ] Commands actually run in a clean environment.
- [ ] Entry points and their integration-test layer are unambiguous.
- [ ] Consistent with the repo layout and ADRs.
- [ ] An agent can tell where to put code and how to verify it.

## Template
```markdown
# Stack — <Product name>

## Overview
- Style: <monolith/modular/services/etc.>
- Repo layout: <single/multi-module + brief map>
- Related: [[Architecture Decision Record]]s, `docs/architecture/` docs

## Layers (bottom-up)
| Layer | Technology | Code location | Build / generate | Test command | Notes |
|---|---|---|---|---|---|
| Migration / schema | <e.g. Flyway/EF/Drizzle> | <path> | <cmd> | <cmd> | |
| Persistence | <e.g. jOOQ/JPA/ORM> | <path> | <cmd> | <cmd> | |
| Domain / service | <e.g. Spring/Nest/domain> | <path> | <cmd> | <cmd> | |
| API | <e.g. REST/GraphQL> | <path> | <cmd> | <cmd> | (if any) |
| UI | <e.g. React/Vaadin/Next> | <path> | <cmd> | <cmd> | (if any) |
| End-to-end | <e.g. Playwright/Cypress> | <path> | <cmd> | <cmd> | |

## Integration test layer (per entry point)
| Entry point | Integration layer | Runs against |
|---|---|---|
| <UI / API / job> | <which layer's tests> | <real DB / testcontainers / stubbed deps> |

## E2E scope
- <Use cases and/or test-case journeys covered by browser/E2E tests>

## Conventions
- <naming, package/module rules, error handling, transaction boundaries, validation location>

## Build / run
- Build: `<command>`
- Test (all): `<command>`
- Run locally: `<command>`
```
