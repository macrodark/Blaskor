# Policy — what a non-human actor may change

An agent or script can be given work, but only in some areas. The code lists what it may read and write, and denies the parts that keep the system running.

![Policy — what a non-human actor may change](diagrams/08-ai-zone-policy.svg)

[PNG](diagrams/08-ai-zone-policy.png) · [Mermaid source](diagrams/src/08-ai-zone-policy.mmd)

## Rules
- Human, admin and system actors are allowed by the policy; server role checks still apply.
- Non-human actors operate under a scoped permission allowlist. The write and install capabilities of the protected spine (page editor, cart, kernel, module install and authentication) are denied.
- Output of bots and the page generator is stored as a draft ([diagram 9](09-draft-to-publish.md)).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":15,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  human["<b>Human editor or admin</b><br/>[Person]<br/>Signed session<br/>with a role"]:::person
  agent["<b>Non-human actor</b><br/>[Agent with API key<br/>or page generator]<br/>Default actor is<br/>treated as AI"]:::ext
  pol["<b>AI policy</b><br/>[Component]<br/>Non-human actors<br/>operate under a scoped<br/>permission allowlist"]
  subgraph writable["AI-writable domains (examples)"]
    direction LR
    c["<b>Content</b><br/>pages,<br/>templates"]
    m["<b>Media</b><br/>assets and<br/>folders"]
    s["<b>Settings</b><br/>site<br/>settings"]
  end
  subgraph spine["Protected spine —<br/>denied: write, install"]
    direction TB
    pe["<b>Page editor</b>"]
    ke["<b>Kernel</b><br/>and module<br/>install"]
    au["<b>Auth</b><br/>sessions and<br/>credentials"]
    ca["<b>Cart</b>"]
  end
  draft[("<b>Draft page</b><br/>output of bots and<br/>the page generator")]
  human -->|"allowed; server role<br/>checks still apply"| pol
  agent -->|"requests a capability"| pol
  pol -->|"allow: read<br/>and write"| writable
  pol -.->|"deny: write,<br/>install"| spine
  c -->|"agent output saved as"| draft
  human -->|"reviews and<br/>publishes"| draft
  s ~~~ m
  m ~~~ c
  draft ~~~ legend
  subgraph legend["Legend"]
    direction LR
    k1["Component or domain"]:::sys
    k2["Denied for non-human actors"]:::fail
    k3["External actor"]:::ext
    k1 ~~~ k2
    k3 ~~~ k4
    k4["dashed arrow = refused path"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class pol,c,m,s sys; class pe,ke,au,ca fail; class draft store;
```

</details>
