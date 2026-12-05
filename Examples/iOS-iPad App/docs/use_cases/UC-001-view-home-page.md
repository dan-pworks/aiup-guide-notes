# UC-001: View home page

- Status: Draft
- Primary actor: Visitor
- Secondary actors: Signed-in User
- Trigger: Actor opens the app/home screen.
- Requirements: FR-001, FR-004, NFR-002
- Layers: UI

## Preconditions
- PRE-1: The application is running.

## Main success scenario
1. Actor opens the home screen.
2. If the actor is not signed in, system shows the title and two sign-in options with labels "<provider logo> Sign up with Google" and "<provider logo> Sign up with Apple" (links to UC-002).
3. If the actor is signed in, system shows the signed-in user's display name and email.
4. If a sign-in error indicator is present, system shows a clear error message and keeps sign-in options visible.

## Alternative / exception flows
### AF-1: Signed-in user has no email (at step 3)
- Condition: Provider did not supply email.
- Steps:
  1. System shows display name and an "Email not provided" placeholder.
  2. Use case ends.

## Business rules
- BR-001-1: Home screen shows sign-in options only when the actor is not authenticated.
- BR-001-2: Home screen shows name and email only for an authenticated user.

## Postconditions
- Success: POST-S-1: Home screen renders the correct state (signed-out or signed-in).
- Failure: POST-F-1: No authentication state is changed.

## Data / notes
- See [Entity Model](../entity_model.md) and [Glossary](../glossary.md).
- Open questions: none.