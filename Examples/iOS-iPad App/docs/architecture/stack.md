# Stack — iOS/iPad App (Example)

## Overview
- Style: SwiftUI iOS/iPadOS app (single target).
- Repo layout: Xcode project.

## Layers (bottom-up)
| Layer | Technology | Code location | Build / generate | Test command | Notes |
|---|---|---|---|---|---|
| Config / capabilities | Xcode capabilities, xcconfig | project settings / `*.xcconfig` | Xcode build | - | Sign in with Apple capability; Google config |
| Auth adapter | Swift (AuthenticationServices, GoogleSignIn) | `Auth/` | `xcodebuild build` | `xcodebuild test` | maps provider result to profile |
| Domain/model | Swift | `Models/` | `xcodebuild build` | `xcodebuild test` | `AuthenticatedUser` |
| UI | SwiftUI | `Features/Home/` | `xcodebuild build` | UI tests | home screen + error state |
| End-to-end | XCUITest | `SocialLoginAppUITests/` | `xcodebuild test` | `xcodebuild test` | sign-in journey (mock/stub provider in tests) |

## Integration test layer (per entry point)
| Entry point | Integration layer | Runs against |
|---|---|---|
| UI (home/sign-in) | SwiftUI view model + mocked auth adapter | stubbed provider responses |

## E2E scope
- UC-001 and UC-002 covered by TC-001.

## Conventions
- No secrets in source control; use xcconfig/env/keychain as appropriate.
- Carry `UC-00x` / `BR-00x` IDs in test names/comments.
- Show friendly error; never expose token/internal details.

## Build / run
- Run: Xcode ⌘R
- Test: `xcodebuild test -scheme SocialLoginApp -destination 'platform=iOS Simulator,name=iPhone 16'`