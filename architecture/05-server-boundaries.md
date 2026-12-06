# Components — server-side boundaries

Checks that live once, in a shared library, instead of being repeated in each of the API route files. A check that exists once cannot be forgotten in one route.

![Components — server-side boundaries](diagrams/05-server-boundaries.svg)

[PNG](diagrams/05-server-boundaries.png) · [Mermaid source](diagrams/src/05-server-boundaries.mmd)

## Boundaries
| Boundary | Guarantee | Failure mode | Covered by |
|---|---|---|---|
| Request gate | Stages of [diagram 4](04-request-pipeline.md) run for every API path | — | 16 tests (lockdown and payment auth file); CSRF script with 28 checks |
| Body reader | JSON only, size cap, strict schema, unknown keys rejected | bad request with a code | used by route schemas across the API |
| Public error filter | Only short codes leave the server | internal detail stays in logs | 9 checks |
| Audit writer | Append-only; identifiers stored only as a keyed hash | write failure → 503, no session issued | 18 + 7 checks |
| Model gateway | Only module allowed to call the provider host; model allowlist; token caps | 410 while switched off | 13 + 10 tests; a test fails if any other server file references the host |

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart LR
  subgraph gate["Request gate — single entry point"]
    direction TB
    csrf["<b>CSRF / CORS check</b><br/>[Component]<br/>Exact origin allowlist"]
    lock["<b>Lockdown gate</b><br/>[Component]<br/>Closes unfinished routes"]
    rate["<b>Rate guard</b><br/>[Component]<br/>Refuses if it cannot count"]
    sess["<b>Session + site binding</b><br/>[Component]<br/>Signed claim is authority"]
  end
  routes["<b>Route handlers</b><br/>[Container: API route files]<br/>Pages, media, users, billing, mail"]
  subgraph lib["Shared libraries — used by every route"]
    direction TB
    body["<b>Body reader</b><br/>[Component: Zod]<br/>Strict schemas"]
    perr["<b>Public error filter</b><br/>[Component]<br/>Short codes only"]
    audit["<b>Audit writer</b><br/>[Component]<br/>Keyed hashes, append-only"]
    aigw["<b>AI gateway</b><br/>[Component]<br/>Only path to the model API"]
  end
  csrf -->|"passes"| lock
  lock -->|"passes"| rate
  rate -->|"passes"| sess
  sess -->|"forwards"| routes
  routes -->|"parses input"| body
  routes -->|"maps errors"| perr
  routes -->|"records events"| audit
  routes -.->|"model calls,<br/>switched off"| aigw
  aigw ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Component"]:::sys
    k2["frame = mandatory boundary<br/>dashed arrow = disabled path"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:12px;
  class lock,csrf,rate,sess,routes,body,perr,audit,aigw sys;
```

</details>
