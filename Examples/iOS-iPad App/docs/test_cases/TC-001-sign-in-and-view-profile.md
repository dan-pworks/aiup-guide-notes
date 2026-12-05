# TC-001: Sign in and view profile

- Status: Draft
- Related use cases: UC-001, UC-002 (in order)
- Priority: High

## Objective
Verify a visitor can sign in with a social provider and see their name and email on the home screen.

## Actors / roles
- Visitor / Signed-in User

## Preconditions / test data
- PRE-1: App running with Google sign-in configured (test account).
- Data: Google test user name="Ada Lovelace", email="ada@example.com".

## Steps
| # | Use case | Actor action (concrete) | Expected result (observable) |
|---|---|---|---|
| 1 | UC-001 | Open home screen | Screen shows "Sign up with Google" and "Sign up with Apple" options |
| 2 | UC-002 | Select "Sign up with Google" and complete provider sign-in as Ada | App returns to home screen |
| 3 | UC-001 | View home screen | Home screen shows "Ada Lovelace" and "ada@example.com"; sign-in options are not shown |

## Postconditions
- POST-1: User is authenticated and profile is visible.

## Alternative paths
- TC-001a: cancel at provider -> home shows "Sign-in was cancelled." and no profile.
- TC-001b: provider error -> home shows "Sign-in failed. Please try again." and no profile.