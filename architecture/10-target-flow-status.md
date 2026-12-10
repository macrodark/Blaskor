# Product direction — target flow and its state in code

The goal is a site owner who does not know what hosting, a domain or DNS are: buy a domain if wanted, add email, pick a plan, describe the site in one prompt, get a published site, then edit it live where the editor shows exactly what is published. This page shows which steps exist in code today.

![Product direction — target flow and its state in code](diagrams/10-target-flow-status.svg)

[PNG](diagrams/10-target-flow-status.png) · [Mermaid source](diagrams/src/10-target-flow-status.mmd)

## Traceability (revision `569a37c`)
| # | Step | State | Evidence |
|---|---|---|---|
| 1 | Account and site | Built, registration closed | Member registration provisions a tenant; registration is closed |
| 2 | Buy a domain | Not in the codebase | An integration hook exists so an external domain checkout can add services to the same order; the purchase flow itself is not in this codebase |
| 3 | Email service | Built, switched off | Mailboxes, aliases and mail-domain DNS, against a hosted-email provider. Simulated by default; the live provider stays off until it is explicitly enabled. Mailbox, alias, DNS and domain-inventory data are not stored in KV, D1 or R2. Charged on the same order as a domain checkout |
| 4 | Connect domain to hosting | Not in the codebase | Sites are served at a public path per site; no custom hostname field in the site registry |
| 5 | Choose a plan and pay | Built, checkout closed | Embedded checkout session, signed webhooks, server entitlement table |
| 6 | One prompt to a page | Built, switched off; one page per prompt, not a whole site | Ordered gates → model gateway → schema check → draft |
| 7 | Generated images | Not in the codebase | No image-generation call in code |
| 8 | Basic cart | Partial | A cart section exists, but the generator emits content sections only; the shop API stays dark until it is flagged on |
| 9 | Publish | Built (allowlisted accounts) | Revision check and publish gate |
| 10 | Live editor with labeled sections | Built (tenant editor allowlist-only) | The section catalog declares a label per field; section names match the sections panel and path bar |
| 11 | Editor equals live page | Partial | Editor canvas and public renderer are separate implementations kept to shared rules; no full-page parity test found |

Steps marked "not in the codebase" are in development: they are part of the goal and are not available. Phases and order: [roadmap](../README.md#roadmap).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":25,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  u["<b>Site owner</b><br/>[Person]<br/>No hosting or DNS<br/>knowledge assumed"]:::person
  s1["<b>1. Account and site</b><br/>Tenant provisioning<br/>built, registration<br/>closed"]
  s2["<b>2. Buy a domain</b><br/>registrar purchase<br/>flow; not in the<br/>codebase"]
  s3["<b>3. Email service</b><br/>mailboxes, aliases,<br/>mail DNS; built,<br/>switched off"]
  s4["<b>4. Connect domain to hosting</b><br/>custom hostname for<br/>the site; not in<br/>the codebase"]
  s5["<b>5. Choose a plan and pay</b><br/>embedded checkout,<br/>signed webhooks;<br/>built, checkout closed"]
  s6["<b>6. One prompt to a page</b><br/>model gateway,<br/>schema-checked draft;<br/>built, switched off;<br/>one page per prompt"]
  s7["<b>7. Generated images</b><br/>no image-generation call<br/>in code"]
  s8["<b>8. Basic cart</b><br/>cart section and shop<br/>API exist; added by hand;<br/>shop API off"]
  s9["<b>9. Publish</b><br/>revision check and<br/>publish gate built; tenant<br/>publishing needs a plan"]
  s10["<b>10. Live editing, labeled sections</b><br/>section catalog with<br/>field labels built; tenant<br/>editor allowlist-only"]
  s11["<b>11. Editor matches live site</b><br/>two renderers kept to<br/>shared rules; partial;<br/>no full parity test"]
  u -->|"signs up"| s1
  s1 -->|"optional"| s2
  s2 -->|"optional add-on, same order"| s3
  s2 -->|"points DNS"| s4
  s1 -->|"selects"| s5
  s5 -->|"unlocks"| s6
  s6 -->|"asks for"| s7
  s6 -->|"asks for"| s8
  s6 -->|"saves draft"| s9
  s9 -->|"then"| s10
  s10 -->|"must equal"| s11
  s11 ~~~ legend
  subgraph legend["Legend — state in code at the audited commit"]
    direction LR
    k1["Built, usable by allowlisted accounts"]:::sys
    k2["Built, switched off or closed"]:::ext
    k3["Partial"]:::partial
    k4["Not in the codebase (direction)"]:::fail
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef partial fill:#FEF7E6,stroke:#B45309,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class s1,s5,s6,s3 ext; class s9,s10 sys; class s8,s11 partial; class s2,s4,s7 fail;
```

</details>
