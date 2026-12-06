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
sequenceDiagram
  autonumber
  actor U as Staff user
  participant G as Request gate
  participant L as Login handler
  participant R as Failure counters (KV)
  participant A as Audit log
  Note over U,A: Legend — solid arrow: call · dashed arrow: reply · numbers: execution order
  U->>G: POST login (email, password)
  Note right of G: Lockdown: closed routes are refused with a uniform response.<br/>Allowed requests still pass the remaining checks
  G->>L: Forward
  L->>R: Failures for this IP and account within the configured windows?
  R-->>L: Under limit, or 429 when over it, or 503 if the counter cannot be written
  Note right of L: Strict body schema · constant-time<br/>credential comparison
  L->>A: Record outcome (hashed identifiers only)
  A-->>L: Written — if not, 503 and no cookie
  L-->>U: Signed session cookie (host-only, Strict), or the same 401 for unknown user and wrong password
```

</details>
