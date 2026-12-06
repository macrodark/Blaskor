# States — page lifecycle

A page is always in one of three stored states. The diagram lists the only transitions the server accepts.

![States — page lifecycle](diagrams/11-page-lifecycle-states.svg)

[PNG](diagrams/11-page-lifecycle-states.png) · [Mermaid source](diagrams/src/11-page-lifecycle-states.mmd)

Transitions are API actions (publish, unpublish, archive); unknown actions are rejected as a bad request. Unpublish and archive never need the publish gate. An archived page can return to Draft, or be published directly through the gate.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
stateDiagram-v2
  direction TB
  [*] --> Draft: create
  Draft --> Draft: save, revision must match
  Draft --> Published: publish (human, gate)
  Published --> Published: edit live (gate again)
  Published --> Draft: unpublish
  Draft --> Archived: archive
  Published --> Archived: archive
  Archived --> Draft: unpublish or draft
  Archived --> Published: publish (human, gate)
  note right of Published
    Publish gate
    platform site: QA approval for this revision and content hash
    tenant site: active plan that allows publishing
  end note
  note left of Draft
    Legend
    box: stored page status
    arrow: allowed transition and trigger
    stale revision sent by the client: 409
    agents and API keys reach Draft only
  end note
```

</details>
