# Entity Model — Spring Social Login (Example)

## Overview (ER diagram)
```mermaid
erDiagram
    AUTHENTICATED_USER {
        string provider PK
        string provider_subject PK
        string display_name
        string email
    }
```

## Entities

### AuthenticatedUser (session identity)
Description: The identity of the signed-in user, derived from the social provider claims. Not a local account database in this scope.

| Attribute | Type | Required | Constraints / rules | Notes |
|---|---|---|---|---|
| provider | enum(GOOGLE,APPLE) | yes | one of supported providers | part of identity |
| provider_subject | string | yes | provider-stable unique id | part of identity |
| display_name | string | yes | non-empty | shown on home |
| email | string | no | valid email when present | Apple may omit on later sign-ins |

Relationships:
- None (single identity in session for this scope).

## External / boundary entities
- Google/Apple identity provider: source of authentication and profile claims.