# Testing

What is tested, how, and the latest recorded result. The deploy rule requires typecheck with 0 errors and a suite with 0 failures; any exception is recorded as such ([ADR-0010](../decisions/0010-deploy-from-a-clean-package-with-a-recorded-rollback-point.md)).

The source is private, so these are recorded results of runs on the private repository; they cannot be re-run from this repository. Counts are taken from the run output.

## Latest run
| Item | Value |
|---|---|
| Revision | `569a37c` (2026-12-05 21:14 ET) |
| Run | 2026-12-06, 10:59:59 – 11:09:06 ET |
| Typecheck | `tsc` on the server and browser projects: exit 0 |
| Test runner | `node --test` (Node 24.22.1) with `tsx`, `--test-concurrency=1`, 216 test files |
| Result | **944 tests · 942 pass · 0 fail · 2 skipped** |
| Skipped | 1: deploy-package check, the package is not present on the test machine · 1: renderer byte-identity check marked `SKIP` |
| Module independence | 38 modules × 5 failure modes = **190 cases, 190 pass, 0 fail** |
| Desktop client (separate Swift project, revision `ebaf0e0`, run 2026-12-06) | Node: 46 tests, 46 pass, 0 fail · Swift: 12 tests, 0 failures · [run summary](run-summary-desktop-ebaf0e0.md) |

Source: the runner's own summary lines, reproduced in [run-summary-569a37c.md](run-summary-569a37c.md); the full log stays with the private repository.

## How tests are written
- **No network, fake secrets.** Bindings (KV, D1, R2) are in-memory doubles; secrets are generated test strings.
- **Attack-style regression tests.** Security scripts replay hostile requests (cross-tenant, forged, malformed) and are kept in the suite.
- **Real handlers.** Tests import the production middleware and route handlers instead of re-implementing them.
- **DOM tests** use jsdom for the editor and admin.
- **Contract tests** pin boundaries: e.g. a test lists every server file that references the model provider host and fails if the list changes.

## Coverage by control
| Control | Tests or checks | Document |
|---|---|---|
| Lockdown and payment auth | 16 tests | [auth model](../security/auth-model.md) |
| CSRF and bearer keys | 28 checks | [auth model](../security/auth-model.md) |
| Cross-tenant attempt script | 33 checks | [isolation](../security/multi-tenant-isolation.md) |
| SQL scope guard | 6 tests | [isolation](../security/multi-tenant-isolation.md) |
| Operator view across tenants | 18 tests | [isolation](../security/multi-tenant-isolation.md) |
| Session store / revocation | 11 checks | [auth model](../security/auth-model.md) |
| Password hashing | 7 + 8 checks | [auth model](../security/auth-model.md) |
| Login audit | 18 + 7 checks | [logging](../security/logging-and-pii.md) |
| Public error codes | 9 checks | [logging](../security/logging-and-pii.md) |
| Stored-HTML and public render XSS | 9 + 5 checks | [draft to publish](../architecture/09-draft-to-publish.md) |
| Publish and draft guards | 26 + 21 checks | [draft to publish](../architecture/09-draft-to-publish.md) |
| Page audit log | 26 checks | [draft to publish](../architecture/09-draft-to-publish.md) |
| Kill switch and gateway | 13 + 10 tests | [AI boundary](../security/ai-boundary.md) |
| Assistant (redaction, injection screen) | 10 tests | [AI boundary](../security/ai-boundary.md) |
| Deploy package precheck | 20 tests | [deploy](../architecture/06-deploy-rollback.md) |
| Desktop client: pure logic (URL, idle, settings, catalog, session) | 32 Node + 12 Swift tests | [desktop client](../architecture/14-desktop-client.md) |
| Desktop client: source rules (no native API client, memory-only session, no dependencies) | 12 Node tests | [desktop client](../architecture/14-desktop-client.md) |

"Tests" are runner-counted test cases; "checks" are assertion calls in a single-script test file (that file counts as one test for the runner).

## Rollback strategy
Covered in [deploy and rollback](../architecture/06-deploy-rollback.md): previous package kept, rollback point recorded before upload, additive-only migrations.
