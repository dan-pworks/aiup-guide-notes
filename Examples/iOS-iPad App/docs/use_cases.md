# Use Case Diagram — iOS/iPad Social Login (Example)

Actors and use cases (PlantUML version: [use_cases.puml](use_cases.puml)).

```mermaid
flowchart LR
    visitor([Visitor])
    user([Signed-in User])

    subgraph SYS["iOS/iPad Social Login"]
        UC001((UC-001 View home page))
        UC002((UC-002 Sign in with social provider))
    end

    visitor --> UC001
    visitor --> UC002
    user --> UC001
    UC002 -. "<<include>>" .-> UC001
```

## Actors

| Actor | Description |
|---|---|
| Visitor | Unauthenticated person |
| Signed-in User | Authenticated person (after UC-002) |

## Use cases

| ID | Use case | Primary actor | Spec |
|---|---|---|---|
| UC-001 | View home page | Visitor / Signed-in User | [UC-001-view-home-page.md](use_cases/UC-001-view-home-page.md) |
| UC-002 | Sign in with social provider | Visitor (secondary: Social Provider) | [UC-002-sign-in-with-social-provider.md](use_cases/UC-002-sign-in-with-social-provider.md) |

## Relationships

| From | Relation | To | Note |
|---|---|---|---|
| UC-002 | `<<include>>` | UC-001 | After sign-in (or failure), the home screen is shown (UC-001) |
