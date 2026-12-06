# ADR-0007: Objects of other tenants or users answer 404

**Status:** Accepted

## Context

Returning `403` for an object that exists but belongs to someone else confirms its existence and invites enumeration (IDOR probing).

## Decision

We will look up objects with the owner and tenant taken from the session and answer `404 not_found` when the object is missing *or* not owned, with the same body in both cases.

## Consequences

- Identifiers are not secrets, but probing them reveals nothing.
- Handlers cannot implement the check differently: ownership is part of the query, not a later comparison.
