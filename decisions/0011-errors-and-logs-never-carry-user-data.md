# ADR-0011: Errors and logs never carry user data

**Status:** Accepted

## Context

Error messages from upstream services, stack traces and request bodies can contain personal data, tokens or internal details. Audit trails need to correlate events without storing who did what in clear text.

## Decision

We will send clients only short code-like errors; anything else is logged server-side, truncated, and replaced with a generic code. Audit records are append-only and fail closed; identifiers are stored as a keyed hash with a platform secret (the pepper); raw IP addresses, session ids, bodies, cookies and tokens are never stored; long fields are capped. First-party analytics are daily aggregates without cookies.

## Consequences

- Logs can be shared for debugging without exposing personal data in clear text.
- Investigations correlate by hash, which requires access to the pepper and is therefore restricted.
