# Dynamic — one API request, stage by stage

Every API request passes the same ordered gate before any handler runs. Cheap checks run first, so a rejected request costs no storage reads or writes.

![Dynamic — one API request, stage by stage](diagrams/04-request-pipeline.svg)

[PNG](diagrams/04-request-pipeline.png) · [Mermaid source](diagrams/src/04-request-pipeline.mmd)

## Stages
| # | Stage | On rejection | Why at this position |
|---|---|---|---|
| 1 | CORS preflight | allowed only for listed origins | Carries no credentials |
| 2 | Model routes | refused as disabled | Before session, body or rate guard ([ADR-0008](../decisions/0008-model-provider-access-with-a-compile-time-kill-switch.md)) |
| 3 | Retired API keys | unauthenticated | No storage lookup needed |
| 4 | CSRF | forbidden | Exact `Origin` allowlist, else same-origin fetch metadata; payment webhooks exempt (signature checked in the handler) ([ADR-0009](../decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)) |
| 5 | Site selector conflict | bad request | Path, header and query must agree |
| 6 | Lockdown | closed response | Unfinished routes refused before anything is counted |
| 7 | Rate guard | too many requests | Repeated requests are limited before any handler work |
| 8 | Session ↔ site binding | session dropped → unauthenticated | No distinct status that would confirm a token is valid on another site ([ADR-0005](../decisions/0005-tenant-authority-comes-from-the-signed-session-never-from-the-request.md)) |
| 9 | Scoped bindings | throws on unscoped access | Tenant prefix on key-value keys, tenant folder on object keys, SQL tenant id bound to the server value |
| 10 | Handler | bad request on schema errors, not found on foreign objects | Schema-checked body, size cap; foreign objects answer 404 ([ADR-0003](../decisions/0003-typescript-strict-and-zod-as-the-source-of-truth-at-every-boundary.md), [ADR-0007](../decisions/0007-objects-of-other-tenants-or-users-answer-404.md), [ADR-0011](../decisions/0011-errors-and-logs-never-carry-user-data.md)) |
| 11 | Response headers | — | Security headers on every response, including a content security policy |

Session verification inside the handler checks signature, header, Zod claims, expiry, role and site first; the revocation list is read only after the signature passes, and an unavailable revocation store rejects ([ADR-0006](../decisions/0006-fail-closed-when-a-dependency-or-secret-is-missing.md)).

Animated version: [request-pipeline.svg](animated/request-pipeline.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  c["<b>1. Admin SPA</b><br/>API request with session cookie and Origin"]
  g1["<b>2. Request gate: first checks</b><br/>Preflight answered first (no credentials).<br/>Model routes refused while switched off.<br/>Retired API keys: unauthenticated.<br/>CSRF: exact Origin allowlist, else forbidden.<br/>Conflicting site selectors: rejected"]
  g2["<b>3. Lockdown gate, then rate guard</b><br/>closed routes refused;<br/>too many requests: limited"]
  g3["<b>4. Site binding</b><br/>A session signed for another site is dropped:<br/>the handler sees no session (401, no oracle)"]
  e["<b>5. Tenant-scoped bindings</b><br/>KV keys prefixed per tenant · object keys<br/>under the tenant folder · SQL must bind site_id"]
  h["<b>6. Route handler</b><br/>verifies signature and claims,<br/>then asks the revocation list"]
  k[("<b>Revocation list (KV)</b><br/>store unavailable means reject")]
  b["<b>7. Body</b><br/>schema-checked, size cap"]
  d[("<b>Store (D1 / KV / R2)</b><br/>query bound to the server-side site;<br/>other tenants' rows: none")]
  r["<b>8. JSON response</b><br/>404 for foreign objects"]
  c --> g1
  g1 -->|"passes"| g2
  g2 -->|"passes"| g3
  g3 -->|"wraps bindings"| e
  e -->|"forwards"| h
  h <-->|"revoked?"| k
  h -->|"parses"| b
  b -->|"queries"| d
  d -->|"row, or none"| r
  r ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Step, numbered in execution order"]:::sys
    k2[("Data store")]:::store
    k3["each step can end the request"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class c,g1,g2,g3,e,h,b,r sys; class k,d store;
```

</details>
