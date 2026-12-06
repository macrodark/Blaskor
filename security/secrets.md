# Secrets

Where secrets live, how code reads them, and what happens when one is missing.

## Storage
- Production secrets are Cloudflare platform secrets, readable only by server functions. None is in the source tree, the browser bundle or this repository.
- Local development values live in an ignored file; the deploy precheck refuses to package it, along with tests, scripts, docs and configs (20 tests).
- Operator credentials are kept in a private vault outside every repository; tooling references their location, never their value.

## Reading rules
| Secret | Rule when missing or short |
|---|---|
| Session signing key | Below a minimum length → token operations throw → request fails |
| Audit pepper | Below a minimum length, no default → callers refuse, no session issued |
| Payment webhook secrets | One per flow; a missing secret or a failed signature check rejects the event before it is processed |
| Model provider key | Unused while the compile-time switch is off |

## Derived values
API keys are shown once at creation and stored as SHA-256 hashes. Audit identifiers are a keyed hash, never the raw value. Customer and directory passwords are stored as hashes only.

## Repository scan
Before publication this repository was scanned for keys, tokens, emails, IP addresses, hashes, tenant identifiers and internal paths across all files, including SVG and PNG metadata.
