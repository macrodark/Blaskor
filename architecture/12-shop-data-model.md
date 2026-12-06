# Data — shop schema (entity level)

The shop's entities and how they relate. Every table is keyed by tenant, so two tenants can use the same product or order id without colliding.

![Data — shop schema (entity level)](diagrams/12-shop-data-model.svg)

[PNG](diagrams/12-shop-data-model.png) · [Mermaid source](diagrams/src/12-shop-data-model.mmd)

## Notes
- Money is stored as integer minor units, not floating point.
- Order creation is idempotent: a retry with the same key returns the same order.
- Customer passwords are stored only as hashes.
- Migration is additive; the shop API stays dark until its feature flag is on.
- The diagram shows entities and relations, not columns.

<details><summary>Mermaid source (renders natively on GitHub)</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryBorderColor":"#374151","primaryTextColor":"#111827","lineColor":"#4B5563","clusterBkg":"#FAFAFA","clusterBorder":"#9CA3AF","edgeLabelBackground":"#FFFFFF","tertiaryColor":"#FFFFFF","actorBkg":"#F3F4F6","actorBorder":"#374151","noteBkgColor":"#FFFFFF","noteBorderColor":"#9CA3AF","signalColor":"#374151","signalTextColor":"#111827"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":60,"htmlLabels":true,"wrappingWidth":260}}}%%
erDiagram
  SETTINGS ||--o{ PRODUCT : "configures"
  PRODUCT ||--|{ VARIANT : "sold as"
  CUSTOMER |o--o{ CART : "owns (guest carts allowed)"
  CART ||--|{ CART_ITEM : "contains"
  VARIANT ||--o{ CART_ITEM : "referenced by"
  CUSTOMER |o--o{ ORDER : "places (guest orders allowed)"
  ORDER ||--|{ ORDER_ITEM : "contains"
  ORDER ||--o{ ORDER_EVENT : "history"
  ORDER ||--o{ REFUND : "refunded by"
  COUPON |o--o{ ORDER : "discounts"
  COUPON |o--o{ CART : "applied to"
  SHIPPING |o--o{ CART : "selected for"
  SHIPPING |o--o{ ORDER : "ships with"
  IDEMPOTENCY }o--|| ORDER : "deduplicates"
```

</details>
