# ADR-0003: TypeScript strict and Zod as the source of truth at every boundary

**Status:** Accepted

## Context

Inputs arrive from browsers, webhooks, cookies and stored JSON. Hand-written checks drifted from the TypeScript types they were meant to guarantee, and an unvalidated field is the usual start of injection, mass-assignment and tenant-confusion bugs.

## Decision

We will compile TypeScript in strict mode, in two projects (server and browser). Every external input is parsed with a Zod schema and the static type is derived from the schema, never declared separately. Request bodies go through one helper that rejects non-JSON, oversized bodies and unknown keys. Session claims are parsed with a strict object schema. Tenant identifiers are a *branded* type that only the schema can produce.

## Consequences

- One definition per shape: the runtime check and the type cannot disagree.
- Unknown fields fail with `400` instead of being silently stored.
- Zod must be bundled into the deployed functions; the bundling script fails if any external Zod or CDN import remains in its output.
