# ADR-0012: The desktop client loads the admin in a web view, with no native API client

**Status:** Accepted

## Context

A desktop app for the admin could call the API itself. A native HTTP client does not run on the product origin, so its writes would arrive with no origin or a foreign one, and the exact allowlist of [ADR-0009](0009-exact-origin-allowlist-for-state-changing-requests.md) would have to be widened or bypassed for it. A native client would also need its own place to keep a session, and its own sign-in code.

## Decision

The macOS client, Blaskor Desk, loads the existing admin from the product origin in a web view and lets the page make every request. Native code makes no HTTP request to the product API; a source-level test in the client repository fails if a native HTTP client appears, if a native request targets the API, or if an in-page request is not same-origin. The session lives in a non-persistent web data store, so cookies stay in memory and quitting the app ends the session; the app keeps only the base URL and the idle time in its preferences. Sign-in, and every admin feature, are the admin's own. On quit, and on idle close, the page sends the existing logout request, with a 2-second cap. The web view navigates only within the configured origin.

## Consequences

- The server needs no change and no new origin; adding this client does not weaken the allowlist.
- The client has no credentials to store, rotate or leak, and the session ends when the app exits.
- The client depends on the admin's pages and needs a network connection; it has no offline mode.
- The user signs in again on every launch.
- Closing for inactivity quits without a warning.
- The "no native client" rule is checked by reading source, not by observing traffic.
