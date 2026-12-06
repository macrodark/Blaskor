# ADR-0009: Exact origin allowlist for state-changing requests

**Status:** Accepted

## Context

Cookie-authenticated APIs are exposed to cross-site request forgery. Wildcard origin rules (for example, any preview subdomain) widen the attack surface. A native desktop client needed API access.

## Decision

We will reject `POST/PUT/PATCH/DELETE` to API prefixes unless `Origin` is in an exact allowlist of production hosts; without `Origin`, `Sec-Fetch-Site` must be `same-origin`. Foreign origins receive no CORS headers at all. Payment webhooks are exempt and verify their signature in the handler. The macOS client does not add an origin: it loads the admin from the Blaskor origin in a web view, and native code never calls the API directly (enforced by a test in the client repository).

## Consequences

- Preview deployments cannot perform writes with production cookies.
- Adding a client never weakens the server rule.
