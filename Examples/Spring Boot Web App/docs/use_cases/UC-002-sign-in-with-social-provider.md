# UC-002: Sign in with social provider

- Status: Draft
- Primary actor: Visitor
- Secondary actors: Social Provider (Google, Apple)
- Trigger: Visitor selects "Sign up with Google" or "Sign up with Apple" on the home page.
- Requirements: FR-002, FR-003, FR-004, FR-005, NFR-001, NFR-003
- Layers: UI, Service

## Preconditions
- PRE-1: Visitor is not signed in.
- PRE-2: Selected social provider is configured.

## Main success scenario
1. Visitor selects "Sign up with Google" or "Sign up with Apple".
2. System redirects the visitor to the selected provider's authentication page.
3. Visitor authenticates and consents at the provider.
4. Provider returns an authentication result to the system.
5. System validates the result and reads profile claims (display name, email when present).
6. System creates an authenticated session for the user.
7. System redirects to the home page showing the user's name and email (UC-001).

## Alternative / exception flows
### AF-1: Visitor cancels/denies consent (at step 3/4)
- Condition: Provider returns cancellation/denial.
- Steps:
  1. System redirects to home page with an error indicator.
  2. System shows "Sign-in was cancelled." (UC-001 step 4).
  3. Use case ends with no authenticated session.

### AF-2: Provider/error response invalid (at step 4/5)
- Condition: Missing/invalid result, token exchange failure, or provider error.
- Steps:
  1. System logs technical detail without secrets.
  2. System redirects to home page with an error indicator.
  3. System shows "Sign-in failed. Please try again."
  4. Use case ends with no authenticated session.

## Business rules
- BR-002-1: Only Google and Apple are accepted providers.
- BR-002-2: A session is created only after a valid provider authentication result.
- BR-002-3: Error messages must not expose secrets, tokens, or internal stack traces.

## Postconditions
- Success: POST-S-1: Authenticated session exists with display name and email (if provided).
- Failure: POST-F-1: No authenticated session is created; user remains a Visitor.

## Data / notes
- See [Entity Model](../entity_model.md), [ADR-001](../architecture/decisions/ADR-001-auth-provider-integration.md).
- Open questions: see [open_questions.md](../open_questions.md) (OQ-001).