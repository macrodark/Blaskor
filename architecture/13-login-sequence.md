# Dynamic — staff login

What happens between pressing "sign in" and receiving a session cookie, including every point where the server refuses.

![Dynamic — staff login](diagrams/13-login-sequence.svg)

[PNG](diagrams/13-login-sequence.png) · [Mermaid source](diagrams/src/13-login-sequence.mmd)

## Notes
- Login failures are limited per IP and per account; if the counter cannot be written the login is refused instead of allowing unlimited guesses.
- Unknown user and wrong password return the same body, so accounts cannot be enumerated.
- No audit entry, no session ([ADR-0006](../decisions/0006-fail-closed-when-a-dependency-or-secret-is-missing.md)).
- Session cookie: host-only, `SameSite=Strict`, signed token with a unique id; logout revokes the token until its expiry.
- Directory passwords are stored only as a slow hash. Missing configuration refuses the request.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  u["<b>1. Staff user</b><br/>POST login (email, password)"]:::person
  g["<b>2. Request gate</b><br/>Lockdown: closed routes are refused with a<br/>uniform response; allowed requests still<br/>pass the remaining checks"]
  l["<b>3. Login handler</b><br/>failures for this IP and account<br/>within the configured windows?"]
  r[("<b>Failure counters (KV)</b><br/>under limit, or 429 when over it,<br/>or 503 if the counter cannot be written")]
  c["<b>4. Credential check</b><br/>strict body schema ·<br/>constant-time comparison"]
  a[("<b>5. Audit log</b><br/>outcome recorded, append-only;<br/>if not written: 503 and no cookie")]
  s["<b>6. Response</b><br/>signed session cookie (host-only, Strict),<br/>or the same 401 for unknown user<br/>and wrong password"]
  u --> g
  g -->|"forward"| l
  l <-->|"count"| r
  l -->|"under limit"| c
  c -->|"record"| a
  a -->|"written"| s
  s ~~~ legend
  subgraph legend["Legend"]
    direction TB
    k1["Step, numbered in execution order"]:::sys
    k2[("Data store")]:::store
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class g,l,c,s sys; class r,a store;
```

</details>
