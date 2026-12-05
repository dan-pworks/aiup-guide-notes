# Requirements Catalog — iOS/iPad Social Login (Example)

## Status legend
Proposed | Accepted | Implemented | Verified | Deferred | Deprecated

## Functional requirements
| ID | Requirement | Priority | Status | Use cases | Notes |
|---|---|---|---|---|---|
| FR-001 | As a visitor, I want to see the home page with Google and Apple sign-in options so that I can choose how to sign in. | Must | Proposed | UC-001 | Link/button text: `<logo> Sign up with Google/Apple` |
| FR-002 | As a visitor, I want to sign in with Google so that I can access the app without a password. | Must | Proposed | UC-002 | |
| FR-003 | As a visitor, I want to sign in with Apple so that I can access the app without a password. | Must | Proposed | UC-002 | |
| FR-004 | As a signed-in user, I want to see my name and email on the home page so that I know I am signed in. | Must | Proposed | UC-001, UC-002 | |
| FR-005 | As a visitor, I want to see a clear error message when sign-in fails so that I know what happened. | Must | Proposed | UC-002 | No sensitive details. |

## Non-functional requirements
| ID | Category | Requirement | Measure / acceptance criterion | Status |
|---|---|---|---|---|
| NFR-001 | Security | Auth secrets/keys are not exposed in source control. | Keys in config/xcconfig/keychain as appropriate; no secrets in repo/logs. | Proposed |
| NFR-002 | Usability | Sign-in options and errors are clear on iPhone/iPad. | Labels show provider logo + "Sign up with <Provider>"; error visible on home page. | Proposed |
| NFR-003 | Privacy | Only minimum profile data is used. | Only display name and email are read/displayed. | Proposed |

## Constraints
| ID | Constraint | Rationale | Status |
|---|---|---|---|
| CON-001 | iOS/iPadOS app (Swift/SwiftUI). | Project target platform. | Accepted |
| CON-002 | Use Google and Apple as identity providers. | Stated requirement. | Accepted |

## Assumptions
- A-1: Apple may not return email on subsequent sign-ins; the app displays email when provided.
- A-2: "Sign up" label is used for the first-time sign-in entry point (same flow can also authenticate returning users). 

## Open questions
- See [open_questions.md](open_questions.md).