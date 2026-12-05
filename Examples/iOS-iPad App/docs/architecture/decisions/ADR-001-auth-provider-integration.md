# ADR-001: Use native/provider SDKs for social sign-in

- Status: Accepted
- Date: 2026-06-13
- Deciders: Project team
- Related: FR-002, FR-003, NFR-001, CON-001, CON-002

## Context
The app needs Google and Apple sign-in on iOS/iPadOS with minimal profile data and no local passwords.

## Options considered
1. Apple `AuthenticationServices` + Google Sign-In SDK — platform-native/official, best UX.
2. Manual OAuth2 flow — more control, higher security/maintenance risk.
3. Third-party auth SaaS — fast, adds dependency/cost.

## Decision
Use `AuthenticationServices` for Apple and Google Sign-In SDK for Google, behind a small auth adapter interface.

## Consequences
- Positive: native UX, standard security handling, testable via adapter.
- Negative / trade-offs: two provider integrations; Apple email may be missing on later sign-ins.
- Follow-ups: keep secrets in config; mock adapter in tests.