# Components — admin kernel and fault isolation

The admin is a small kernel plus installable modules. If one module breaks, it is switched off and listed as failed; the rest of the admin keeps working.

![Components — admin kernel and fault isolation](diagrams/03-admin-kernel-fault-isolation.svg)

[PNG](diagrams/03-admin-kernel-fault-isolation.png) · [Mermaid source](diagrams/src/03-admin-kernel-fault-isolation.mmd)

## Mechanism
1. The kernel reads the module manifest (38 modules, 12 enabled).
2. Each module follows one standard lifecycle (register, boot, mount, unmount, destroy); the kernel calls the lifecycle steps through a sandbox that returns a fallback value on error.
3. An exception or a missing script marks the module failed in the registry; its menu link is removed and the sidebar lists it as failed.
4. Modules communicate only through the event bus; each listener runs isolated, so a throwing listener does not stop delivery to others.
5. The spine (page editor, cart, kernel, authentication) is protected: extensions go through the control API, not by rewriting spine modules ([ADR-0004](../decisions/0004-kernel-with-isolated-installable-modules.md)).

## Evidence
An independence harness boots the kernel in an isolated context and applies five failure modes to every module: removed from the manifest, disabled, factory throws, boot throws, script missing. Run of 2026-12-06 at revision `569a37c`: **38 × 5 = 190 cases, 190 pass, 0 fail**.

Animated version: [module-isolation.svg](animated/module-isolation.svg).

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
flowchart TB
  man[("<b>Module manifest</b><br/>[JSON registry]<br/>module list, enabled flags")]
  subgraph core["Kernel — protected spine"]
    direction LR
    ker["<b>Kernel</b><br/>[Component]<br/>Boots modules from manifest"]
    sbx["<b>Sandbox</b><br/>[Component]<br/>every lifecycle call guarded,<br/>fallback on error"]
    reg["<b>Registry</b><br/>[Component]<br/>Loaded and failed lists"]
  end
  subgraph mods[" "]
    direction LR
    modsT["<b>Installable modules</b>"]:::ttl
    ma["<b>Page editor module</b><br/>[Component]<br/>boots normally"]
    mb["<b>Module B</b><br/>[Component]<br/>throws during boot"]
    mc["<b>Media module</b><br/>[Component]<br/>boots normally"]
  end
  bus["<b>Event bus</b><br/>[Component, kernel]<br/>Each listener isolated"]
  man -->|"read at boot"| ker
  ker -->|"boots every module through"| sbx
  sbx -->|"register, boot, mount"| ma
  sbx -->|"register, boot"| mb
  sbx -->|"register, boot, mount"| mc
  mb -.->|"error caught, module marked failed"| reg
  ma -.->|"publishes events"| bus
  mc -.->|"publishes events"| bus
  bus ~~~ legend
  subgraph legend["Legend"]
    direction LR
    k1["Component"]:::sys
    k2["Failed, contained:<br/>menu link removed, listed<br/>as failed; others keep running"]:::fail
    k3[("Data store")]:::store
    k4["dashed arrow = event or error path"]:::key
  end
  classDef sys fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827;
  classDef ext fill:#FFFFFF,stroke:#6B7280,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827;
  classDef store fill:#E6EDF5,stroke:#1E3A5F,stroke-width:1.5px,color:#111827;
  classDef fail fill:#FDF2F2,stroke:#B91C1C,stroke-width:2px,stroke-dasharray:5 4,color:#111827;
  classDef person fill:#FFFFFF,stroke:#111827,stroke-width:1.5px,color:#111827;
  classDef ttl fill:#FAFAFA,stroke:#FAFAFA,color:#111827,font-size:14px;
  classDef key fill:#FFFFFF,stroke:#FFFFFF,color:#374151,font-size:14px;
  class ker,sbx,reg,bus,ma,mc sys; class mb fail; class man store;
```

</details>
