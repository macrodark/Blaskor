# Authentication model

Who can sign in, what proves identity on later requests, and how each part fails.

## Principals
| Principal | Credential | Session | Reach |
|---|---|---|---|
| Platform staff | Allowlisted email + password; platform-level writes also require a second factor | Host-only staff session cookie | Admin API for the platform site |
| Tenant editor | Opened from a signed-in member account that owns the site | Host-only editor session, scoped to that site | Only the editor routes of that site |
| Member | Email + password; Google, Apple, X sign-in built (public UI hidden) | Member session with a site claim | Member API |
| API client | Bearer key, shown once and stored only as a hash | none | Permissions per key; capabilities denied to agents stay denied |
| Platform operator | Platform staff session whose account is on a separate operator allowlist | Staff cookie | Read-only tenant view |

## Session tokens
Signed session tokens. Verification order: signature → header → claims (strict schema) → expiry → role → site. The revocation list is read only after the signature passes, so forged tokens cost no storage reads. No revocation store, or a read error, is a rejection. Each token has a unique id; logout revokes it until expiry. The signing secret must meet a minimum length or token operations fail.

Cookies: `HttpOnly; Secure; SameSite=Strict; Path=/`, host-only.

## Passwords and guessing
- Directory passwords: stored only as a slow hash.
- Login limits: per IP and per account; if a counter write fails on login or register, the request is refused as unavailable.
- Same 401 body for unknown user and wrong password; the reason is kept in the audit log only.
- Registration needs an emailed one-time code consumed before any account is written; while closed, every input gets the same neutral 200.

## CSRF
State-changing requests to API prefixes need an `Origin` in an exact allowlist, else `Sec-Fetch-Site: same-origin`. Bearer-key requests without cookies and signature-verified payment webhooks are exempt.

## Lockdown
Public registration, social sign-in and checkout stay closed unless an explicit server flag opens them. The lockdown runs before the rate guard, so a refused call writes nothing.

## Tests
Lockdown and payment auth: 16 tests. CSRF with bearer keys: 28 checks. Session store: 11 checks. Password hashing: 7 + 8 checks. Login audit: 18 + 7 checks.

Diagram: [staff login](../architecture/13-login-sequence.md).
