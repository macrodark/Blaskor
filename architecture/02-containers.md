# Containers — what runs where

The deployable parts and the stores they use. One Cloudflare Pages project serves static files and server functions from the same origin, so cookies and the origin allowlist cover everything.

![Containers — what runs where](diagrams/02-containers.svg)

[PNG](diagrams/02-containers.png) · [Mermaid source](diagrams/src/02-containers.mmd)

## Containers
| Container | Runtime | Responsibility | Talks to |
|---|---|---|---|
| Admin SPA | Browser, TypeScript | Kernel + modules; never holds secrets | API over HTTPS, same origin |
| Public site renderer | Pages Functions (workerd) | Server-renders published pages per tenant | Key-value store |
| API | Pages Functions (workerd) | Pages, media, settings, auth, shop, billing, assistant, control API | D1, KV, R2 (optional), mail worker |
| Desktop client | macOS app (in development) | Loads the admin from the Blaskor origin; session in memory only | Same API, same origin rules ([ADR-0009](../decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)); details in [14](14-desktop-client.md) |
| Relational stores (D1, SQLite) | Cloudflare | Shop, assistant, stats, game; tenant rows carry `site_id` | — |
| KV | Cloudflare | Pages, settings, directory, sessions/revocations, registry, audit | — |

## Why one origin
Public pages are served outside the API request gate. Same-origin admin and API means the CSRF rule is one exact allowlist, and session cookies can be host-only (`Secure`, `HttpOnly`, `SameSite=Strict`).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":25,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  subgraph browser["Clients — untrusted"]
    direction LR
    desk["<b>Blaskor Desk</b><br/>[Container: Swift,<br/>WKWebView]<br/>macOS shell<br/>around the admin"]
    admin["<b>Admin SPA</b><br/>[Container: TypeScript]<br/>Kernel + installable<br/>modules"]
    pub["<b>Visitor browser</b><br/>[HTML, TypeScript]<br/>Loads published pages"]
  end
  subgraph edge[" "]
    direction TB
    edgeT["<b>Cloudflare edge —</b><br/><b>trusted</b>"]:::ttl
    mw["<b>Request gate</b><br/>[Container: Functions middleware]<br/>API: CSRF, lockdown,<br/>rate guard, site binding"]
    rend["<b>Public renderer</b><br/>[Container: Pages Functions]<br/>Server-renders published<br/>pages per site"]
    api["<b>Portal API</b><br/>[Container: Pages Functions, TS + Zod]<br/>API route files"]
    mail["<b>Mail worker</b><br/>[Container: Cloudflare Worker]<br/>Contact and account mail"]
  end
  subgraph data[" "]
    direction LR
    dataT["<b>Data —</b><br/><b>Cloudflare storage</b>"]:::ttl
    d1[("<b>Relational stores</b><br/>[D1, SQLite]<br/>Tenant rows bound<br/>to site_id")]
    r2[("<b>Object store</b><br/>[R2, optional]<br/>Media files")]
    kv[("<b>Key-value store</b><br/>[Workers KV]<br/>Pages, settings, users,<br/>revocations, counters")]
  end
  desk -->|"loads admin pages<br/>in a web view;<br/>HTTPS, product<br/>origin only"| mw
  admin -->|"JSON, HTTPS<br/>same-origin cookie"| mw
  pub -->|"GET, HTTPS"| mw
  mw -->|"forwards accepted<br/>API requests"| api
  mw -->|"public pages<br/>are served outside<br/>the API gate"| rend
  rend -->|"reads published<br/>pages"| kv
  api -->|"SQL scoped<br/>by site_id"| d1
  api -->|"tenant-prefixed<br/>keys"| kv
  api -->|"service binding"| mail
  api -.->|"tenant folder,<br/>when bound"| r2
  kv ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Blaskor container"]:::sys
    k2[("Data store")]:::store
    k1 ~~~ k2
    k3["frame = trust boundary<br/>dashed arrow = optional binding"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef ttl fill:#FAFAFA,stroke:#FAFAFA,color:#111827,font-size:14px;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class desk,admin,pub,mw,rend,api,mail sys; class d1,kv,r2 store;
```

</details>
