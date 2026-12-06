# ADR-0002: Edge runtime on Cloudflare Pages Functions

**Status:** Accepted

## Context

Blaskor serves many small sites. Requirements: global latency without operating servers, per-request isolation, managed storage, and zero fixed infrastructure cost during pre-launch.

## Decision

We will run the public site, the admin and the API on Cloudflare Pages with Pages Functions (workerd), using D1 (SQLite) for relational data, Workers KV for users, session revocation and counters, and a service binding to a separate Worker for mail.

## Consequences

- No servers to patch; deploys are immutable and addressable by id, which makes rollback a redeploy.
- Platform limits apply (bundle size, CPU time, KV eventual consistency); designs must tolerate KV being briefly stale or unavailable (see ADR-0006).
- Vendor coupling is accepted and contained to bindings declared in one configuration file.
