# Process — deploy and rollback

How a change reaches production and how it is undone. Rollback is a redeploy of a package kept on disk, so it takes one command and no rebuild.

![Process — deploy and rollback](diagrams/06-deploy-rollback.svg)

[PNG](diagrams/06-deploy-rollback.png) · [Mermaid source](diagrams/src/06-deploy-rollback.mmd)

## Rules
1. Typecheck 0 errors and test suite 0 failures, or no deploy; any exception is recorded as such.
2. Record the current production deployment as the rollback point.
3. Build a clean package; a precheck refuses tests, scripts, docs and configs in it, and a missing session store binding (20 tests).
4. Deploy with an absolute working directory; the output must confirm that server functions were uploaded, else the deploy is treated as failed.
5. Live checks after deploy (wrong password, no session and forged cookie each answer 401; logout clears the cookie); on failure, redeploy the known-good package or use the platform rollback to the recorded deploy.
6. Database migrations are additive only (`CREATE … IF NOT EXISTS`), so a code rollback never needs a data rollback.

## Why rule 4
A deploy that uploads static files without the server functions leaves the API down. Rule 4 makes that outcome detectable at once, so the recorded rollback point is used immediately ([ADR-0010](../decisions/0010-deploy-from-a-clean-package-with-a-recorded-rollback-point.md)).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TD
  a["<b>Change on a branch</b><br/>[git]"] -->|"submitted"| b["<b>Typecheck + full test suite</b><br/>[tsc strict, node --test]"]
  b -->|"0 errors, 0 failures"| f["<b>Record current production deploy</b><br/>= rollback point"]
  f -->|"then"| e["<b>Build and precheck clean package</b><br/>[script] refuses tests, scripts, docs, configs,<br/>and a missing session store"]
  e -->|"clean"| g["<b>Deploy</b> [deploy CLI, absolute working dir]<br/>output must list the Functions bundle"]
  g -->|"deployed"| h{"<b>Live checks</b><br/>wrong password 401, no session 401,<br/>forged cookie 401, logout clears the cookie"}
  h -->|"pass"| i["<b>Record</b><br/>result of the deploy is logged"]
  h -->|"fail"| r["<b>Roll back</b><br/>redeploy the known-good package<br/>or platform rollback to the recorded deploy"]
  r -->|"re-run checks"| h
  i ~~~ legend
  subgraph legend["Legend"]
    direction LR
    k1["Step"]:::sys
    k2["Recovery path"]:::fail
    k3["diamond = gate; nothing continues<br/>without passing it"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:12px;
  class a,b,e,f,g,i,h sys; class r fail;
```

</details>
