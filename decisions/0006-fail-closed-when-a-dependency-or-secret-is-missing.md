# ADR-0006: Fail closed when a dependency or secret is missing

**Status:** Accepted

## Context

Edge platforms have partial failures: a binding can be missing in a preview environment, a KV read can fail. Failing open in those moments turns an outage into a security incident.

## Decision

We will reject instead of degrading for every security decision: a missing or short signing secret means no session; a missing revocation store or failed read rejects the session; a missing audit pepper returns `503`; if the login rate counter cannot be written, login answers `503` instead of allowing unlimited attempts. There are no hard-coded fallback secrets.

## Consequences

- Some outages are louder (users are logged out), by design.
- Revocation lookups run only after signature, expiry and role pass, so forged cookies cost no storage reads.
