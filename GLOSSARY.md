# Glossary

| Term | Meaning in this repository |
|---|---|
| ADR | Architecture Decision Record: a short numbered document with context, decision and consequences ([decisions/](decisions/)) |
| C4 model | A way to draw software at four zoom levels: context, containers, components, code. Diagrams 1–3 and 5 use it |
| CSRF | Cross-site request forgery: another website making the user's browser send a request with the user's cookies |
| D1 | Cloudflare's SQLite database service, used for shop, assistant, stats and game data |
| Draft | A page version stored but not public; agents and API keys can only create drafts |
| Edge | Servers close to the visitor that run the code (Cloudflare Workers runtime, `workerd`) instead of one central server |
| Fail closed | When a dependency or secret is missing, refuse the request instead of continuing without the protection |
| IDOR | Insecure Direct Object Reference: reaching another user's record by changing an id in the request |
| Kernel | The small admin core that loads modules, isolates their failures and provides the event bus |
| KV | Cloudflare Workers KV: a key-value store, used for pages, settings, users, sessions and audit |
| Labeled section | A block of a page (hero, gallery, contact…) whose fields carry human labels; the editor, the sections panel and the generator use the same names |
| Module | An installable admin feature (Pages, Media, Users…) loaded by the kernel; 38 registered, 12 enabled |
| Notarization | Apple's check of a Mac app for distribution outside the App Store; without it, Gatekeeper rejects the app until the user opens it manually |
| PII | Personally identifiable information: email, IP address, name, message text |
| Pepper | A server-side secret mixed into hashing, so stored hashes cannot be checked by guessing without it |
| Publish gate | The server check a page must pass before going public: page-write role, revision match, and plan or QA approval |
| R2 | Cloudflare object storage, used for media files when bound |
| Revision (`rev`) | A counter on each page; a save must send the revision it edited, otherwise 409 |
| Same origin | Same scheme, host and port. A page may call its own origin with its cookie; other origins are refused by the allowlist ([ADR-0009](decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)) |
| Spine | The protected part of the admin that agents may not modify |
| Tenant | One site sharing the platform; identified by a validated site id |
| Web view | A browser engine embedded in an app; the macOS client shows the admin in one (`WKWebView`) |
| Zod | A TypeScript library that validates data at runtime against a schema and derives the static type from it |
