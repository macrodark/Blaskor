# Data — where tenant data lives and how it is fenced

Many sites share one deployment and the same stores. Isolation is enforced by wrapping each store per request, so a handler cannot address another tenant's data even by mistake.

![Data — where tenant data lives and how it is fenced](diagrams/07-tenant-data-model.svg)

[PNG](diagrams/07-tenant-data-model.png) · [Mermaid source](diagrams/src/07-tenant-data-model.mmd)

## Per-tenant stores (wrapped)
| Store | Fence | Contents |
|---|---|---|
| KV | Every per-tenant key carries a tenant prefix; list results are stripped back to that tenant | Pages, settings, user directory, media index, mutation log, backups |
| SQL (D1) | Every statement must bind the tenant id to the server value; statements that could escape that predicate are refused | Shop, site assistant (stats and game tables are platform-wide) |
| Object storage (R2) | Keys must live under a tenant folder and cannot climb out of it | Media files (binding optional) |

## Platform stores (global by design)
Session revocations (by token hash), login lockout counters, the site registry (written only by server code), owner links, idempotency slots, platform audit. They are global because a tenant must not be able to reset its own lockout or forge its own registry record.

## Failure mode
Any violation throws a scope error before the store is touched; re-scoping an already scoped environment also throws. 6 tests cover the SQL guard; 18 tests cover the read-only operator view across tenants.

Data model of the shop: [diagram 12](12-shop-data-model.md). Animated version of the three rejection paths: [cross-tenant-rejection.svg](animated/cross-tenant-rejection.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":15,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  req["<b>API request</b><br/>[Selector: path, header or query]<br/>Names a site; grants nothing"]
  gate["<b>Request gate</b><br/>[Component]<br/>Session signed for another<br/>site is dropped"]
  wrap["<b>Scoped bindings</b><br/>[Component, per request]<br/>Wraps every per-tenant store once"]
  subgraph tenant[" "]
    direction LR
    tenantT["<b>Per-tenant data —</b><br/><b>reachable only</b><br/><b>through the wrapper</b>"]:::ttl
    kv[("<b>Key-value</b><br/>tenant-prefixed keys<br/>pages, settings,<br/>directory, media index,<br/>mutation log")]
    sql[("<b>SQL</b><br/>every statement<br/>binds site_id;<br/>shop, site assistant")]
    obj[("<b>Object storage</b><br/>tenant folder<br/>media files (optional)")]
  end
  subgraph platform[" "]
    direction TB
    platformT["<b>Platform data —</b><br/><b>global by design</b>"]:::ttl
    ses[("<b>Sessions store</b><br/>revocations by token hash,<br/>login lockout counters;<br/>revocations read by handlers,<br/>failures counted by the<br/>login guard")]
    regi[("<b>Site registry</b><br/>one record per site,<br/>written only by server code")]
    paud[("<b>Platform audit</b><br/>append-only,<br/>written by server code")]
  end
  err["<b>Refused access</b><br/>SQL that could<br/>escape the tenant<br/>filter, key outside<br/>the tenant folder,<br/>re-scoping"]
  req -->|"enters"| gate
  gate -->|"selected site"| wrap
  wrap -->|"prefixes<br/>keys"| kv
  wrap -->|"checks<br/>site_id binds"| sql
  wrap -->|"checks<br/>key folder"| obj
  wrap -.->|"throws<br/>scope error"| err
  gate -.->|"checks<br/>signatures only"| ses
  sql ~~~ err
  kv ~~~ tenantT
  paud ~~~ platformT
  ses ~~~ regi
  regi ~~~ paud
  err ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Component"]:::sys
    k2[("Data store")]:::store
    k3["Refused path"]:::fail
    k1 ~~~ k3
    k2 ~~~ k4
    k4["{site} = server-validated site id<br/>dashed arrow = error path"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef ttl fill:#FAFAFA,stroke:#FAFAFA,color:#111827,font-size:14px;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class req,gate,wrap sys; class kv,sql,obj,ses,regi,paud store; class err fail;
```

</details>
