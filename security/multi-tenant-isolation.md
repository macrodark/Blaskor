# Multi-tenant isolation

Many sites (tenants) share one deployment and one set of stores. Isolation means a request for site A can never read or change data of site B, even if a handler has a bug.

## Layers
| Layer | Mechanism | Failure response |
|---|---|---|
| 1. Site selection | The request may name a site through path, header or query; the value is validated by a branded schema. Conflicting selectors are rejected | bad request |
| 2. Session binding | Admin and member sessions carry a signed site claim. If it differs from the selection, the gate removes that session cookie and the handler answers as unauthenticated | unauthenticated (no distinct status) |
| 3. Editor scope | A tenant editor session reaches only the editor routes of that site | session dropped → unauthenticated |
| 4. Store wrappers | Applied once per request: tenant prefix on key-value keys, tenant folder on object keys, SQL tenant id bound to the server value; statements that could escape the tenant predicate are refused | scope error thrown before the store is touched |
| 5. Object lookup | Rows are fetched by tenant and id; anything else is "not found" | 404 ([IDOR](idor-prevention.md)) |

## Deliberately global
Session revocations, login lockout counters, the site registry and the platform audit are not tenant-prefixed, so a tenant cannot clear its own lockout or write its own registry record. They are written only by server code.

## Operator access
The platform operator view is read-only, reads each site through the same wrapper, is rate limited, and audits every successful read and every denial; if a successful read cannot be audited, the response is 404.

## Tests
- Cross-tenant attempt script: 33 checks, kept as a regression test.
- SQL scope guard: 6 tests.
- Operator view across tenants: 18 tests.
- Lockout counters across sites: 3 checks.

Diagram: [tenant data model](../architecture/07-tenant-data-model.md). Animated: [cross-tenant-rejection.svg](../architecture/animated/cross-tenant-rejection.svg).
