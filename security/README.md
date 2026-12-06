# Security

Summaries of each control: what it protects, how it works, how it fails, and which tests cover it. No secrets, keys, hashes or tenant data appear in this repository. Test counts come from the run of revision `569a37c` (2026-12-06); "checks" means assertion calls in a test script's source.

| Document | Threat addressed |
|---|---|
| [Multi-tenant isolation](multi-tenant-isolation.md) | One tenant reading or writing another tenant's data |
| [IDOR prevention](idor-prevention.md) | Guessing or swapping object ids |
| [Authentication model](auth-model.md) | Session forgery, credential guessing, CSRF, account enumeration |
| [Secrets](secrets.md) | Secret leakage through code, logs, packages or defaults |
| [Logging and PII](logging-and-pii.md) | Personal data in logs, errors or audit records |
| [AI boundary](ai-boundary.md) | Model output or agents changing what they should not |
| [Desktop client](../architecture/14-desktop-client.md) | A client widening the origin allowlist, or leaving a session on a shared Mac |

## Principles applied everywhere
1. **Authority from signed state only.** Path, headers, query and body select; the signed session decides.
2. **Fail closed.** A missing secret, store or audit write refuses the request (503) instead of continuing unprotected.
3. **No oracle.** Wrong password, unknown user, foreign object and missing object return the same response.
4. **Enforce once, at a boundary.** Shared libraries and store wrappers, not per-route code.
