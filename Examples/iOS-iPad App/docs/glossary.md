# Glossary — iOS/iPad Social Login (Example)

| Term | Definition | Synonyms to avoid | Notes |
|---|---|---|---|
| Visitor | An unauthenticated person viewing the home page. | anonymous user | |
| Signed-in User | A person who has authenticated through a social provider. | logged user | |
| Social Provider | External identity provider (Google or Apple). | IdP (ok in ADRs) | CON-002 |
| Sign-up/Sign-in | The act of authenticating via a social provider. UI label is "Sign up with ...". | login with password | No local password |
| Home Page | The main screen showing sign-in options or the signed-in identity. | landing page | UC-001 |
| Profile | Minimal identity data: display name and email. | account | NFR-003 |