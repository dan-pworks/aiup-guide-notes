# Stack — Spring Boot Web App (Example)

## Overview
- Style: simple monolith web app.
- Repo layout: single module.

## Layers (bottom-up)
| Layer | Technology | Code location | Build / generate | Test command | Notes |
|---|---|---|---|---|---|
| Config / security | Spring Security + OAuth2 Client | `src/main/java/.../config/` | `./mvnw compile` | `./mvnw test` | provider registration, secrets via env |
| Domain/service | Java | `src/main/java/.../user/` | `./mvnw compile` | `./mvnw test` | map provider claims to profile |
| UI (web) | Spring MVC + Thymeleaf | `src/main/java/.../home/`, `src/main/resources/templates/` | `./mvnw compile` | `./mvnw test` | home page + error display |
| End-to-end | Spring Boot Test / Playwright (optional) | `src/test/java/.../` | `./mvnw test` | `./mvnw verify` | covers sign-in journey |

## Integration test layer (per entry point)
| Entry point | Integration layer | Runs against |
|---|---|---|
| Web UI (home/sign-in) | Web/MVC integration tests | mocked OAuth2 client / test security context |

## E2E scope
- UC-001 and UC-002 covered by TC-001.

## Conventions
- No secrets in source control; use env vars (`GOOGLE_CLIENT_ID`, etc.).
- Carry `UC-00x` / `BR-00x` IDs in test names/comments.
- Show friendly error; never expose provider/token internals.

## Build / run
- Run: `./mvnw spring-boot:run`
- Test: `./mvnw test`