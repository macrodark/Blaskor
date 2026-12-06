# Dynamic — one API request, stage by stage

Every API request passes the same ordered gate before any handler runs. Cheap checks run first, so a rejected request costs no storage reads or writes.

![Dynamic — one API request, stage by stage](diagrams/04-request-pipeline.svg)

[PNG](diagrams/04-request-pipeline.png) · [Mermaid source](diagrams/src/04-request-pipeline.mmd)

## Stages
| # | Stage | On rejection | Why at this position |
|---|---|---|---|
| 1 | CORS preflight | allowed only for listed origins | Carries no credentials |
| 2 | Model routes | refused as disabled | Before session, body or rate guard ([ADR-0008](../decisions/0008-single-gateway-for-the-model-provider-with-a-compile-time-kill-switch.md)) |
| 3 | Retired API keys | unauthenticated | No storage lookup needed |
| 4 | CSRF | forbidden | Exact `Origin` allowlist, else same-origin fetch metadata; payment webhooks exempt (signature checked in the handler) ([ADR-0009](../decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)) |
| 5 | Site selector conflict | bad request | Path, header and query must agree |
| 6 | Lockdown | closed response | Unfinished routes refused before anything is counted |
| 7 | Rate guard | too many requests, or unavailable if counters cannot be written | On login or register a write failure must not mean unlimited guesses |
| 8 | Session ↔ site binding | session dropped → unauthenticated | No distinct status that would confirm a token is valid on another site ([ADR-0005](../decisions/0005-tenant-authority-comes-from-the-signed-session-never-from-the-request.md)) |
| 9 | Scoped bindings | throws on unscoped access | Tenant prefix on key-value keys, tenant folder on object keys, SQL tenant id bound to the server value |
| 10 | Handler | bad request on schema errors, not found on foreign objects | Strict schema-checked body, size cap; errors are short codes ([ADR-0003](../decisions/0003-typescript-strict-and-zod-as-the-source-of-truth-at-every-boundary.md), [ADR-0007](../decisions/0007-objects-of-other-tenants-or-users-answer-404.md), [ADR-0011](../decisions/0011-errors-and-logs-never-carry-user-data.md)) |
| 11 | Response headers | — | Security headers on every response, including a content security policy |

Session verification inside the handler checks signature, header, Zod claims, expiry, role and site first; the revocation list is read only after the signature passes, and an unavailable revocation store rejects ([ADR-0006](../decisions/0006-fail-closed-when-a-dependency-or-secret-is-missing.md)).

Animated version: [request-pipeline.svg](animated/request-pipeline.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
sequenceDiagram
  autonumber
  participant C as Admin SPA
  participant G as Request gate
  participant E as Tenant-scoped bindings
  participant H as Route handler
  participant K as Revocation list (KV)
  participant D as Store (D1 / KV / R2)
  Note over C,D: Legend — solid arrow: call · dashed arrow: reply · numbers: execution order · notes: checks that can end the request
  C->>G: API request with session cookie and Origin
  Note right of G: Preflight answered first (no credentials).<br/>Model routes refused while switched off.<br/>Retired API keys: unauthenticated.<br/>CSRF: exact Origin allowlist, else forbidden.<br/>Conflicting site selectors: rejected
  Note right of G: Lockdown gate (closed routes), then rate<br/>guard (limited, or refused if it cannot count)
  Note right of G: A session signed for another site is dropped:<br/>the handler sees no session (401, no oracle)
  G->>E: Wrap bindings with the selected site
  Note right of E: KV keys prefixed per tenant · object keys under<br/>the tenant folder · SQL must bind site_id
  E->>H: Forward request with scoped bindings
  H->>K: Verify signature and claims, then revoked?
  K-->>H: Not revoked — store unavailable means reject
  Note right of H: Strict schema-checked body, size cap, unknown keys rejected
  H->>D: Query bound to the server-side site
  D-->>H: Row, or none (other tenants' rows also none)
  H-->>C: JSON — errors only as short codes, 404 for foreign objects
```

</details>
