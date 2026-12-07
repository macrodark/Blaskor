# Blaskor

**Blaskor is built to turn one prompt into a published website that its owner can edit live, with hosting, domain, email and plan in the same service.**

The target: anyone who needs a website or wants to replace the one they have (individuals, freelancers, small teams and organizations, and businesses of any size, from a one-person shop to a large company) describes what they need in one sentence, with no template to pick and no prior experience with hosting, domains or DNS required. Blaskor generates the site with its content, images and a basic cart, publishes it, and opens it in an editor where every section is labeled and matches the live page exactly. Domain, email, hosting and plan are bought in the same place.

**Status: public site live at [blaskor.com](https://www.blaskor.com); product in active development.** The public site serves a home page with a product overview and a browser game with its own sign-up (its page is still marked in progress). The product itself is not open to customers: product registration stays closed and the admin sign-in is limited to allowlisted accounts. The core loop (prompt → page draft → editor → publish) is built and tested, and stays switched off or limited to allowlisted accounts. The [roadmap](#roadmap) gives the state of every step. No customers or users are claimed.

This repository documents the architecture, decisions, security controls and test evidence behind that goal. It does not contain the product source.

> **Diagram review in progress.** A step-by-step audit of the architecture diagrams against the source code found statements in diagrams [04](architecture/04-request-pipeline.md), [05](architecture/05-server-boundaries.md), [06](architecture/06-deploy-rollback.md), [09](architecture/09-draft-to-publish.md) and [13](architecture/13-login-sequence.md) that do not match the code. All diagrams are being re-verified, and the affected ones will be corrected and replaced. Until then, treat the diagrams as descriptive, not as a specification.

## Table of contents
- [The goal](#the-goal)
- [Who it is for](#who-it-is-for)
- [Roadmap](#roadmap)
- [Evidence for the core loop](#evidence-for-the-core-loop)
- [Overview](#overview)
- [System architecture](#system-architecture)
- [Components](#components)
- [How it works](#how-it-works)
- [Specifications](#specifications)
- [Testing](#testing)
- [What's not in this repo](#whats-not-in-this-repo)
- [Key design decisions](#key-design-decisions)
- [Repository layout](#repository-layout)
- [License](#license)

## The goal
Getting from an idea to a working website usually means several separate decisions and accounts: a builder, a template, a registrar, DNS records, an email host, a payment plan, and a way to edit after launch. Each one is a place where a non-technical owner stops. Blaskor is built to remove those stops:

1. **One prompt, no template.** The owner describes the site; the model composes it from a catalog of labeled sections.
2. **A finished result, not a draft to rebuild.** The target output is a site with content, generated images and a basic cart, ready to publish.
3. **Published, then editable.** The site opens in a live editor whose labeled sections match the sections panel and the published page, so what the owner sees is what visitors get.
4. **One service.** Domain, email, hosting and plan are bought and connected in the same place, without the owner touching DNS.
5. **Drafts only.** The model writes drafts; a person publishes them, through a gate tied to the exact content.

![Prompt to published page, animated](architecture/animated/prompt-to-published.svg)

## Who it is for
- **Site owners** who want a working website and do not want to learn hosting, domains or DNS: anyone who needs a website or wants to replace the one they have, including individuals, freelancers, small teams and organizations, and businesses of any size, from a one-person shop to a large company.
- **Technical reviewers** who want to see how the goal is built: tenant isolation, fault containment, a controlled AI boundary, and test evidence. That is the rest of this repository.

## Roadmap
Each step of the goal, with its real state at revision `569a37c`. States: **Active** (running in production), **Built** (foundation code and tests exist; not a customer-facing feature by itself), **Built, off** (code and tests exist; switched off or limited to allowlisted accounts), **Partial** (part of the step exists), **In development** (not in the codebase yet).

```mermaid
flowchart LR
  subgraph F["Foundation"]
    f1["Tenant isolation, request gate,<br/>sessions, audit"]:::built
    f2["Admin kernel, 38 modules,<br/>fault isolation"]:::built
    f3["Public site live<br/>at blaskor.com"]:::live
  end
  subgraph C["Core loop"]
    c1["One prompt → page draft"]:::off
    c2["Live editor,<br/>labeled sections"]:::off
    c3["Publish gate"]:::off
    c4["Plan and payment"]:::off
    c5["Email service"]:::off
  end
  subgraph S["Complete site"]
    s1["Whole site<br/>from one prompt"]:::partial
    s2["Basic cart<br/>built by the AI"]:::partial
    s3["Editor equals<br/>live page"]:::partial
    s4["Generated images"]:::dev
  end
  subgraph O["One service"]
    o1["Domain purchase"]:::dev
    o2["Domain → hosting<br/>connection"]:::dev
  end
  L["Public launch"]:::dev
  F --> C --> S --> O --> L
  classDef live fill:#15803d,stroke:#14532d,color:#ffffff
  classDef built fill:#dcfce7,stroke:#15803d,color:#111827
  classDef off fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef partial fill:#fef9c3,stroke:#a16207,color:#111827
  classDef dev fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray:4 3
```

Dark green: live. Green: built. Blue: built, off. Yellow: partial. Gray, dashed: in development.

| Phase | Step | State | What exists today |
|---|---|---|---|
| Foundation | Tenant isolation, request gate, sessions, audit | Built | Covered by the suites listed under [Testing](#testing) |
| Foundation | Admin kernel with isolated modules | Built | 38 modules; 190 of 190 failure cases pass |
| Foundation | Public site at blaskor.com | Active | Home page with a product overview; browser game with its own sign-up, marked in progress on its page (checked live 2026-12-06) |
| Core loop | Account and site provisioning | Built, off | Product registration closed; the game sign-up is separate |
| Core loop | One prompt → page draft | Built, off | Gateway to the model provider is switched off in code; the draft passes a schema check |
| Core loop | Live editor with labeled sections | Built, off | Allowlisted accounts; every field carries a label that matches the sections panel |
| Core loop | Publish | Built, off | Allowlisted accounts; publish gate bound to the revision |
| Core loop | Plan selection and payment | Built, off | Checkout closed |
| Core loop | Email service (mailboxes, aliases, mail DNS) | Built, off | Simulated by default; billed on the same order as a domain |
| Complete site | Whole site from one prompt | Partial | One page per prompt today |
| Complete site | Basic cart built by the AI | Partial | Cart section and shop data model exist; the generator does not add it yet; shop API off |
| Complete site | Editor identical to the live page | Partial | Two renderers kept to shared rules; full-page parity test pending |
| Complete site | Generated images | In development | Plan tiers already define image quotas |
| One service | Domain purchase | In development | An order hook lets a domain checkout add services to the same order |
| One service | Domain-to-hosting connection | In development | Sites are served at a public path per site today |
| Launch | Open registration, checkout and generation | In development | Each is behind its own switch |

Only the public site is active for visitors. Nothing listed as Built, off, Partial or In development is available to customers. Evidence per step: [target flow status](architecture/10-target-flow-status.md).

## Evidence for the core loop
The prompt-to-editor handoff is covered by automated tests that pass at revision `569a37c` ([run summary](testing/run-summary-569a37c.md)):

- A model answer (mocked) becomes a valid page draft, scoped to the right tenant, opens in the editor, and survives edit → save → reopen with every section intact.
- Pages from a local simulator (zero network) take the same path.
- Every page-contract fixture keeps its source, version, tenant scope and flow through import → read → editor → save.
- Provider failure, non-JSON output, schema failure or a thrown error each give a clean error with nothing stored; with the switch off the route refuses; the editor still edits existing pages.

## Overview
A site owner edits pages, media and settings in a browser admin; visitors read server-rendered pages at a public path per site. Everything runs as Cloudflare Pages Functions with D1 (SQLite), Workers KV and optional R2 object storage. Many tenant sites share one deployment, each isolated at the session, request and storage layers.

Three properties drive the design:
1. **Isolation.** Tenant authority comes only from a signed session claim; every store is wrapped per request so unscoped access throws ([isolation](security/multi-tenant-isolation.md)).
2. **Containment.** The admin is a kernel plus 38 installable modules; a module that fails is hidden and the rest keep running (190 of 190 failure cases pass).
3. **Controlled automation.** Agents and the page generator write drafts only, inside an explicit capability policy; a person publishes through a gate tied to the exact content ([AI boundary](security/ai-boundary.md)).

## System architecture
Every API request passes the same ordered gate. Simplified to eight stages below; the full eleven-step table (adds CORS preflight, retired keys and response headers) is in [diagram 4](architecture/04-request-pipeline.md).

| # | Stage | On rejection |
|---|---|---|
| 1 | Model routes (while switched off) | refused as disabled, before session or body parsing |
| 2 | CSRF: exact `Origin` allowlist, else same-origin fetch metadata | forbidden |
| 3 | Conflicting site selectors (path, header, query) | bad request |
| 4 | Lockdown of unfinished routes | closed response, nothing written |
| 5 | Rate guard | too many requests, or unavailable if counters cannot be written |
| 6 | Session ↔ site binding | session dropped → unauthenticated |
| 7 | Tenant-scoped stores | thrown before any read |
| 8 | Handler: schema-checked body, role checks | bad request, or not found for foreign objects; codes only |

![Request pipeline, animated](architecture/animated/request-pipeline.svg)

![Containers](architecture/diagrams/02-containers.svg)

All 14 diagrams (C4 context, containers, components; sequences; states; data; desktop client): [architecture/](architecture/README.md).

## Components
| Component | What it does | Document |
|---|---|---|
| Request gate | Ordered checks for every API request; security headers on every response | [04](architecture/04-request-pipeline.md) |
| Store wrappers | Tenant prefix on key-value keys, tenant folder on object keys, SQL tenant id bound to the server value | [07](architecture/07-tenant-data-model.md) |
| Session library | Signed host-only cookies; claims schema-checked; revocation read after signature | [auth model](security/auth-model.md) |
| Admin kernel | Loads modules from a manifest through a sandbox; event bus with isolated listeners | [03](architecture/03-admin-kernel-fault-isolation.md) |
| Page store | Page graph per tenant with revision counter, content hash, audit trail and publish gate | [09](architecture/09-draft-to-publish.md) |
| Public renderer | Server-side render of published pages; allowlist HTML sanitizer | [09](architecture/09-draft-to-publish.md) |
| AI policy + gateway | Capability allow/deny lists for non-human actors; single outbound path to the model provider (switched off) | [08](architecture/08-ai-zone-policy.md) |
| Shop | Tenant-keyed shop records, integer money, idempotent order creation; dark until flagged on | [12](architecture/12-shop-data-model.md) |
| Hosted email | Mailboxes, aliases and mail-domain DNS; simulated by default; no copy of that data in KV, D1 or R2 | [10](architecture/10-target-flow-status.md) |
| Billing | Embedded checkout (closed today); grants only from signature-verified webhooks matched against a server price table | [01](architecture/01-system-context.md) |
| Audit | Append-only; identifiers stored as a keyed hash, never in the clear | [logging](security/logging-and-pii.md) |
| Desktop client (in development) | macOS app that loads the admin from the same origin in a web view; no native API client; session in memory only | [14](architecture/14-desktop-client.md) |

## How it works
- **Request lifecycle**: [diagram 4](architecture/04-request-pipeline.md), animated in [request-pipeline.svg](architecture/animated/request-pipeline.svg).
- **Tenant isolation**: [diagram 7](architecture/07-tenant-data-model.md), attempts and outcomes in [cross-tenant-rejection.svg](architecture/animated/cross-tenant-rejection.svg).
- **Module failure**: [diagram 3](architecture/03-admin-kernel-fault-isolation.md), [module-isolation.svg](architecture/animated/module-isolation.svg).
- **Content to publication**: [diagrams 9 and 11](architecture/09-draft-to-publish.md), [prompt-to-published.svg](architecture/animated/prompt-to-published.svg).
- **Login**: [diagram 13](architecture/13-login-sequence.md).
- **Desktop client**: [diagram 14](architecture/14-desktop-client.md).
- **Deploy and rollback**: [diagram 6](architecture/06-deploy-rollback.md).

## Specifications
- **Runtime:** Cloudflare Pages Functions (`workerd`)
- **Stores:** D1 (shop, assistant, stats, game), Workers KV, R2 optional
- **Language:** TypeScript in strict mode, two projects (server, browser)
- **Validation:** Zod at every request boundary; unknown keys rejected; body size capped
- **Admin:** kernel plus installable modules (38 registered, 12 enabled); a protected spine that agents may not modify
- **Sessions:** signed tokens, unique id per token, revocation store, host-only cookies (`HttpOnly; Secure; SameSite=Strict`)
- **Passwords:** stored only as a slow hash; missing configuration refuses the request
- **Login limits:** per IP and per account; a counter-write failure refuses login instead of opening a guessing window
- **AI generation:** Grok models via the xAI API
- **AI limits (when enabled):** per-user concurrency, hourly and daily caps, and a global daily cap
- **Tooling:** esbuild, tsx, jsdom, `node --test` on Node 24
- **Desktop client (in development):** Swift (SwiftPM), AppKit and a `WKWebView`; macOS 13+; no third-party dependencies

## Testing
Revision `569a37c`, run 2026-12-06: typecheck exit 0; **944 tests, 942 pass, 0 fail, 2 skipped**. Module independence: 190 cases, 190 pass. Desktop client (own revision `ebaf0e0`): 46 Node tests and 12 Swift tests, all pass; not yet exercised against a live sign-in. Coverage per control and method: [testing/](testing/README.md).

**Scope of the evidence.** Code facts and test results refer to revision `569a37c` of the private repository (the desktop client has its own revision, `ebaf0e0`); they are recorded results and cannot be re-run from this repository. Facts about the public site were checked on the live site on the date given. The live deployment is described only at the level of the diagrams; its configuration is not published.

## What's not in this repo
The product source stays private: kernel, editor, renderers, store wrappers, session, payment and gateway code, page contract schemas, deploy scripts, configuration, and all tenant data. This repository does not include executable excerpts. Screenshots are in [demos/](demos/README.md).

## Key design decisions
1. **Edge runtime, one origin** — static files and API on one origin keep CSRF to one allowlist and cookies host-only. [ADR-0002](decisions/0002-edge-runtime-on-cloudflare-pages-functions.md)
2. **Zod as the source of truth** — one schema gives the runtime check and the static type at every boundary. [ADR-0003](decisions/0003-typescript-strict-and-zod-as-the-source-of-truth-at-every-boundary.md)
3. **Kernel with isolated modules** — a module failure is a hidden menu item, not a broken admin. [ADR-0004](decisions/0004-kernel-with-isolated-installable-modules.md)
4. **Authority from the signed session** — request values select, the signed claim decides. [ADR-0005](decisions/0005-tenant-authority-comes-from-the-signed-session-never-from-the-request.md)
5. **Fail closed** — missing secret, store or audit write means refusal. [ADR-0006](decisions/0006-fail-closed-when-a-dependency-or-secret-is-missing.md)
6. **404 for foreign objects** — no existence oracle. [ADR-0007](decisions/0007-objects-of-other-tenants-or-users-answer-404.md)
7. **One model gateway with a compile-time switch** — re-enabling AI needs a reviewed code change. [ADR-0008](decisions/0008-single-gateway-for-the-model-provider-with-a-compile-time-kill-switch.md)
8. **Exact origin allowlist** — state-changing requests need an exact origin, so other sites and preview hosts cannot write with the user's cookies. [ADR-0009](decisions/0009-exact-origin-allowlist-for-state-changing-requests.md)
9. **Clean package, recorded rollback point** — rollback is a redeploy of a kept package, not a rebuild. [ADR-0010](decisions/0010-deploy-from-a-clean-package-with-a-recorded-rollback-point.md)
10. **Codes, not user data, in errors and logs** — clients get short codes; audit identifiers are keyed hashes. [ADR-0011](decisions/0011-errors-and-logs-never-carry-user-data.md)
11. **Desktop client is a web view, not an API client** — adds no origin and keeps no session on disk. [ADR-0012](decisions/0012-desktop-client-loads-the-admin-in-a-web-view-with-no-native-api-client.md)

## Repository layout
| Path | Contents |
|---|---|
| [architecture/](architecture/README.md) | 14 diagrams (Mermaid source, SVG, PNG) with explanations; 4 animated SVGs |
| [decisions/](decisions/README.md) | 12 architecture decision records |
| [security/](security/README.md) | Isolation, IDOR, auth model, secrets, logging and PII, AI boundary |
| [testing/](testing/README.md) | Latest run, method, coverage by control |
| [examples/](examples/README.md) | Why executable excerpts are not published |
| [demos/](demos/README.md) | Screenshots |
| [GLOSSARY.md](GLOSSARY.md) | Terms used in this repository |
| [LICENSE](LICENSE), [NOTICE](NOTICE) | Licensing and notices |

## License

```text
(c) 2026 MACRODARK LLC. Blaskor(TM) is a trademark of MACRODARK LLC.
All rights reserved. Published for reference only.
Developed by MACRODARK LLC with AI assistance (Grok Bot) under human supervision.
Written with Grok.
Pre-release; provided "as is", without warranty. See LICENSE and NOTICE.
```
