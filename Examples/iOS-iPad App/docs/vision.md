# Vision — iOS/iPad Social Login (Example)

## Problem
Users need a simple way to access the app without creating a new password. The app needs a minimal, trusted sign-in entry point on iPhone and iPad.

## Target users / actors
- **Visitor**: an unauthenticated person who wants to sign in.
- **Signed-in User**: a person authenticated via Google or Apple.

## Goals
- G-1: Visitor can see clear Google and Apple sign-in options on the home page.
- G-2: Visitor can sign in using Google or Apple.
- G-3: Signed-in user can see their name and email on the home page.
- G-4: Visitor sees a clear error message when sign-in fails.

## Non-goals (out of scope)
- Local username/password registration or login.
- Account profile editing, roles, or permissions beyond showing identity.
- Storing passwords.
- Multi-factor authentication, account linking, or admin features.

## Key constraints & assumptions
- Uses Apple Sign in with Apple and Google Sign-In SDK on iOS/iPadOS.
- Only basic profile data is needed: display name and email (when provided).
- Secrets/keys are configured via app config/xcconfig, not committed.

## Success measures
- Both sign-in options are visible and labeled "<logo> Sign up with Google/Apple".
- Successful sign-in shows the correct name and email.
- Failed/cancelled sign-in shows an error message and leaves the user unauthenticated.