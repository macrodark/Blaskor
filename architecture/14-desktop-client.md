# Desktop client — Blaskor Desk

A macOS app for working in the Blaskor admin. It is a frame around the web admin: a row of sections and an address row on top, a web view with the admin below. It adds no server surface and reimplements nothing of the admin; sign-in and the page editor are the admin's own.

**Status: in development.** It builds, is signed ad hoc and launches on macOS (Apple silicon). It has not yet been exercised in a window against a live sign-in, it is not notarized, it has no automatic update, and it is not distributed. Facts below refer to revision `ebaf0e0` of the client's private repository, which is separate from the product revision `569a37c`.

![Desktop client](diagrams/14-desktop-client.svg)

[PNG](diagrams/14-desktop-client.png) · [Mermaid source](diagrams/src/14-desktop-client.mmd)

## Facts
| Item | Value |
|---|---|
| Platform | macOS 13 or later; built and tested on arm64 |
| Language and frameworks | Swift 5.9+ (Swift Package Manager), AppKit, WebKit (`WKWebView`) |
| Third-party dependencies | None. A test fails on any package dependency and on any import other than Foundation, AppKit and WebKit |
| Bundle identifier | `com.blaskor.desk` |
| Default base URL | `https://blaskor.com`; changeable in Settings. Only `https`, only an origin (no path, query, fragment or credentials). `http` is accepted only for `localhost`, `127.0.0.1` and `::1`, for local development |
| Idle close | 10 minutes by default; settable from 1 to 120 minutes |
| Local storage | Base URL and idle minutes in `UserDefaults`; no credentials |
| Logic shared with tests | Pure logic (URL rules, idle timer, settings, session classification) is mirrored in JavaScript modules so a plain Node run can test it |

## How it connects
1. The window loads `<origin>/admin#/<section>` in the web view. The section row is a fixed catalog copied from the admin's own navigation; Swift code does not hard-code section routes.
2. Everything the page needs from the server is requested by the page itself, from the product origin, with the session cookie. The native code makes no HTTP request of its own to the product API.
3. After each page load and every 60 seconds, the page asks the server whether the session is still valid. If a session that was valid now answers 401, the web area shows a "session ended" screen with a link to the admin sign-in. A user who never signed in simply sees the admin's sign-in page.
4. Navigation is limited to the configured origin. A link or new-window request to another origin opens in the system browser if it is `https`; anything else is dropped. The app never creates extra web windows.

## Security controls
| Control | How it works | Evidence |
|---|---|---|
| No new origin ([ADR-0012](../decisions/0012-desktop-client-loads-the-admin-in-a-web-view-with-no-native-api-client.md)) | Requests carry the product origin because the page is the product's own; the server allowlist ([ADR-0009](../decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)) is unchanged | Source-level tests: no `URLSession`, no native request aimed at the API, every in-page `fetch` is same-origin (3 tests) |
| Session in memory only | The web view uses a non-persistent data store: cookies are never written to disk and are gone when the app exits, so the next launch shows the sign-in again | Source test on the data-store type; behavior not yet observed in a live window |
| No credentials of its own | No sign-in, code or password handling in the app; no keychain, hashing or HMAC code | Source test over all Swift files |
| Idle close | A timer counts keyboard, pointer and scroll events inside the app (the web area included); at expiry the app quits. Activity in other apps does not count, and the quit has no warning | Timer: 3 Node tests (expiry at 10 minutes, activity resets, configurable time), 1 Swift test; the 1–120 limits: 1 Node test |
| Logout on quit | On quit the page sends the existing logout request; the quit waits at most 2 seconds. If the request fails, the memory-only cookie is lost on exit anyway | Source test (request path, method and the 2-second cap); the server's answer was checked on a throwaway local copy (see below) |
| Origin-limited navigation | Decisions are made on scheme, host and port of the configured origin | URL and navigation rules: 6 Node tests, 2 Swift tests |
| TLS | System default validation; invalid certificates are not accepted | Code review of the challenge handler |
| Sandbox and signing | App Sandbox with outgoing network and user-selected files (read-only, for media upload); hardened runtime; ad hoc signature, no team identity | `codesign --verify --strict` passes and the entitlements were read from the built app (built before `ebaf0e0`; that commit changed no Swift code) |

## Test evidence
| Check | Result | Date |
|---|---|---|
| `npm test` (Node 24, no dependencies), 7 files | 46 tests, 46 pass, 0 fail, 0 skipped | 2026-12-06 |
| `swift test` on macOS (arm64, Swift 6.4), run from a clean checkout of `ebaf0e0` | 12 tests, 0 failures (5 core, 7 session and sign-up classification) | 2026-12-06 |
| `swift build` | Succeeds | 2026-12-06 |
| Build script (`.app` assembly, ad hoc signing, signature verification) and a launch check (process alive after 9 seconds, then quit by script; no sign-in) | Succeeded, as recorded in the client's checkpoint | 2026-12-04 |
| Script run against a throwaway local copy of the server (not the app) | Status check without a session: 401. Admin page: 200. Logout: 200 (with the local test origin allowed in that copy only); the same path with GET: 405. 0 failures | 2026-12-04 |

The 46 Node tests are all logic and source-rule tests; none of them starts the app.

## Not tested yet
- A valid sign-in inside the app window, including the admin's own sign-in steps.
- The "session ended" screen and the idle close in a real window.
- The page editor, uploads and media inside the web view.
- Notarization. Gatekeeper rejects the current build, as expected for an unnotarized app; the first launch needs a manual open.
- Updates: there is no update mechanism.

## Notes
- Diagram 2 labels the desktop link "HTTPS", which is the normal case; the `http` exception exists only for local development. A local server must allow its own origin for writes; the product allowlist is not changed for this.
- The app does not enforce who may see which admin section. The admin does, and the app only reflects the result.
- The 12 Swift tests cover the pure logic; the AppKit and web view code is covered by the source-level Node tests and by launch checks, not by UI tests.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  user["<b>Staff user</b><br/>[Person]<br/>Signs in through the admin's own page"]:::person
  subgraph app["Blaskor Desk — macOS app, in development"]
    direction TB
    frame["<b>Window frame</b><br/>[AppKit]<br/>Section row, address row,<br/>settings window"]
    idle["<b>Idle monitor</b><br/>[AppKit]<br/>Quits after 10 min by default (1–120)<br/>without input inside the app"]
    prefs[("<b>Preferences</b><br/>[UserDefaults]<br/>Base URL and idle minutes only")]
    web["<b>Web view</b><br/>[WKWebView, memory-only data store]<br/>Navigation limited to the configured origin;<br/>status check every 60 s and after each load"]
  end
  nohttp["<b>Native HTTP client</b><br/>None: no URLSession, no direct API calls<br/>(source-level test)"]:::fail
  origin["<b>Blaskor origin</b><br/>[Request gate, admin, API]<br/>Same rules as the browser admin<br/>(ADR-0009)"]
  sysbrowser["<b>System browser</b><br/>[External]<br/>Links to other origins"]:::ext
  user -->|"clicks, types"| frame
  frame -->|"loads origin/admin#/section"| web
  frame <-->|"reads, writes"| prefs
  idle -->|"on expiry: quit the app<br/>(runs the logout below)"| web
  web -->|"page requests from the product origin,<br/>in-memory session cookie, HTTPS"| origin
  web -->|"user-clicked https link<br/>to another origin"| sysbrowser
  web -.->|"on quit: logout request from the page,<br/>2 s cap, best effort"| origin
  app -.-x|"not present"| nohttp
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  class frame,idle,web,origin sys;
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  class prefs store;
```

</details>
