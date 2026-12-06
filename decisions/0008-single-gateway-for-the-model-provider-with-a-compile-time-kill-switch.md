# ADR-0008: Single gateway for the model provider, with a compile-time kill switch

**Status:** Accepted

## Context

Blaskor can call a large-language-model API for page generation. Model calls have cost, data-exposure and abuse risks, and scattered `fetch` calls are hard to audit or stop.

## Decision

We will allow outbound calls to the model API only from one gateway module (plus one guarded assistant provider), with a model allowlist, usage caps, bounded retries that are never charged twice, and user-facing text that does not expose provider pricing. A compile-time constant disables the path entirely: AI routes are refused as disabled before authentication or body parsing, and the guarded fetch throws before any request leaves the worker. No environment variable can override it.

## Consequences

- Turning AI back on requires a reviewed code change and a deploy, not a configuration edit.
- A test fails if any other file in the server tree references the model API host.
- Current state: disabled.
