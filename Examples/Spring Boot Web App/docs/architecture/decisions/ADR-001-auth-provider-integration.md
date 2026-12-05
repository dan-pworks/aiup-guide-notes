# ADR-001: Use Spring Security OAuth2 Client for social sign-in

- Status: Accepted
- Date: 2026-06-13
- Deciders: Project team
- Related: FR-002, FR-003, NFR-001, CON-001, CON-002

## Context
The app needs Google and Apple sign-in with minimal profile data and no local passwords. We need a secure, standard integration.

## Options considered
1. Spring Security OAuth2 Client — standard Spring integration, handles redirects/tokens.
2. Manual OAuth2 implementation — full control, higher security/maintenance risk.
3. Third-party auth SaaS — fast, adds dependency/cost.

## Decision
Use Spring Security OAuth2 Client with provider registrations for Google and Apple.

## Consequences
- Positive: standard flow, less custom security code, fits Spring stack.
- Negative / trade-offs: provider-specific config (Apple) requires care; local dev needs test credentials.
- Follow-ups: configure secrets via env; add mock OAuth2 tests.