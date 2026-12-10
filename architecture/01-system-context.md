# Context — Blaskor and its neighbors

Who touches the system and which outside services it calls. Read this first: every later diagram zooms into one box of this one.

![Context — Blaskor and its neighbors](diagrams/01-system-context.svg)

[PNG](diagrams/01-system-context.png) · [Mermaid source](diagrams/src/01-system-context.mmd)

## Actors and external systems
| Element | Fact |
|---|---|
| Site editor | Edits pages, media and settings through the admin or the tenant editor |
| Visitor | Reads published pages at a public path per site, rendered on the server |
| Platform staff | Allowlisted accounts that administer the platform site; tenant data is reachable only through a read-only operator view, and every read is audited |
| Payment provider | Hosted checkout and signed webhooks; grants come only from verified events |
| Transactional mail | A separate worker reached through a service binding, for platform messages |
| Hosted email provider | Mailboxes, aliases and mail-domain DNS; built, switched off; the live provider is off until explicitly enabled |
| Model provider | Hosted model API for page generation and the site chat assistant; model allowlist on the generation path; switched off by a compile-time constant |

## Invariants
- No browser value is an authorization source; authority is the signed session ([ADR-0005](../decisions/0005-tenant-authority-comes-from-the-signed-session-never-from-the-request.md)).
- The model provider path is refused as disabled before authentication or body parsing while the compile-time switch is set ([ADR-0008](../decisions/0008-model-provider-access-with-a-compile-time-kill-switch.md)).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":25,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  editor["<b>Site editor</b><br/>[Person]<br/>Edits pages and media<br/>of one site"]
  operator["<b>Platform staff</b><br/>[Person]<br/>Administers the platform site;<br/>read-only, audited tenant view"]
  visitor["<b>Visitor</b><br/>[Person]<br/>Reads published sites"]
  blaskor["<b>Blaskor</b><br/>[Software system]<br/>Multi-tenant sites on the edge"]
  cf["<b>Cloudflare platform</b><br/>[External system]<br/>Pages, Workers,<br/>D1, KV, Turnstile"]
  pay["<b>Payment provider</b><br/>[External system]<br/>Checkout,<br/>signed webhooks"]
  ai["<b>Model provider API</b><br/>[External system]<br/>Page generation and<br/>site chat; switched off<br/>in code"]
  email["<b>Hosted email</b><br/><b>provider</b><br/>[External system]<br/>Mailboxes, aliases,<br/>mail DNS; switched off"]
  editor -->|"edits content<br/>HTTPS"| blaskor
  operator -->|"administers<br/>HTTPS"| blaskor
  visitor -->|"requests pages<br/>HTTPS"| blaskor
  blaskor -->|"runs on,<br/>stores data in"| cf
  blaskor -.->|"checkout and signed<br/>webhooks, HTTPS;<br/>checkout closed"| pay
  blaskor -.->|"HTTPS,<br/>switched off"| ai
  blaskor -.->|"hosted email,<br/>switched off"| email
  cf ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Blaskor"]:::sys
    k2["External system"]:::ext
    k3["Person"]:::person
    k4["solid arrow = synchronous call<br/>dashed arrow = disabled / optional"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class blaskor sys; class cf,pay,ai,email ext; class editor,operator,visitor person;
```

</details>
