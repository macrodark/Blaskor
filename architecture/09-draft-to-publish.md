# Flow — from draft to published page

Three sources can create a draft; only a person can publish it, and publishing passes a gate tied to the exact content being published.

![Flow — from draft to published page](diagrams/09-draft-to-publish.svg)

[PNG](diagrams/09-draft-to-publish.png) · [Mermaid source](diagrams/src/09-draft-to-publish.mmd)

## Steps
1. **Editor save**: page graph validated, HTML fields passed through an allowlist sanitizer, optimistic concurrency on `rev` (client sends the revision it edited; a mismatch is a conflict).
2. **API key or generator draft**: a document that must match the page contract; never overwrites a live page or another author's draft (conflict).
3. Every write increments `rev`, records the actor and appends a page audit entry.
4. **Publish** (page-write roles only): on the platform site it needs a QA approval record bound to the same revision and to a content hash computed from the stored page; on a tenant site it needs an active plan that includes publishing (forbidden otherwise).
5. Public read API and server renderer return published pages only; drafts need an authenticated session or key.
6. The editor keeps 3 snapshots per day for 30 days in the browser for restore.

Tests: 26 checks on publish guards, 21 on draft guards, 26 on the page audit log, 4 on revision conflicts. States: [diagram 11](11-page-lifecycle-states.md). Animated: [prompt-to-published.svg](animated/prompt-to-published.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  ed["<b>Editor save</b><br/>[Human, page-write role]<br/>Sends page + expected revision"]:::person
  gen["<b>Page generator</b><br/>[AI path, switched off]<br/>9 ordered fail-closed steps,<br/>schema check included"]:::ext
  bot["<b>Content API client</b><br/>[API key with content write]<br/>Sends a document matching the page contract"]:::ext
  save["<b>Save as draft</b><br/>[Server]<br/>Graph validation, HTML allowlist,<br/>revision check (409 if stale)"]
  cd["<b>Create draft</b><br/>[Server]<br/>409 if the page is live or the<br/>draft belongs to another author"]
  store[("<b>Draft page</b><br/>[Key-value, per tenant]<br/>revision + mutation log entry")]
  pub["<b>Publish</b><br/>[Human, page-write role]<br/>Same revision required"]
  gatep["<b>Publish gate</b><br/>[Server]<br/>Platform site: QA approval for this exact revision and content hash<br/>Tenant site: active plan that allows publishing"]
  no["<b>Refused</b><br/>409 approval missing or content changed<br/>403 plan required"]
  live[("<b>Published page</b><br/>read API + server-rendered<br/>public path per site")]
  ed -->|"PUT"| save
  gen -.->|"valid page contract only"| cd
  bot -->|"page contract"| cd
  save -->|"writes"| store
  cd -->|"writes"| store
  store -->|"reviewed"| pub
  pub -->|"checks"| gatep
  gatep -->|"passes"| live
  gatep -.->|"fails"| no
  no ~~~ legend
  subgraph legend["Legend"]
    direction LR
    k1["Server step"]:::sys
    k2[("Data store")]:::store
    k3["External or disabled source"]:::ext
    k4["Refused"]:::fail
    k5["dashed arrow = disabled or error path"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:12px;
  class save,cd,pub,gatep sys; class store,live store; class no fail;
```

</details>
