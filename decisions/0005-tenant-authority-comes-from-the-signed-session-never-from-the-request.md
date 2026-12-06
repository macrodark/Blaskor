# ADR-0005: Tenant authority comes from the signed session, never from the request

**Status:** Accepted

## Context

Requests can name a site in the path, a header or a query parameter. If any of those is trusted, one tenant can read or write another's data by editing a URL.

## Decision

We will treat the site named by the request as a *selection* only. The authority is the `site` claim inside the signed session. A session whose claim differs from the selection is treated exactly like an invalid one: the gate drops it and the handler answers its normal unauthenticated response. There is no distinct "site mismatch" status, so a token cannot be probed for validity on another site. After the gate, every per-tenant binding is wrapped for the selected site: key-value keys get a tenant prefix, object keys must live under the tenant folder, and SQL statements are refused unless they bind `site_id` to the server-side value.

## Consequences

- Tenant isolation is enforced at the gate and again at the storage binding, so a handler that forgets a filter fails with an error instead of reading another tenant's data.
- The platform scope is explicit and cannot be produced by a tenant identifier (reserved names are rejected by the schema).
- Tests cover selector conflicts, missing selectors and cross-tenant reads.
