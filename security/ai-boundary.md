# AI boundary

How model output and agents are kept from changing what they should not. The model provider path is switched off in code today; these controls exist and are tested anyway.

## Controls
| # | Control | Mechanism |
|---|---|---|
| 1 | Compile-time kill switch | A compile-time constant; model routes are refused as disabled before session, body or rate guard; the guarded fetch throws before a request leaves the worker. No environment variable can override it |
| 2 | Single gateway | Only one module may call the provider host (plus one guarded assistant provider); a test fails if any other server file references it. Model allowlist, usage caps, bounded retries that are never charged twice |
| 3 | Feature flag | Page generation also needs its own server flag; otherwise it is not found |
| 4 | Nine ordered gates | auth → site binding → allowlist (same refusal for every denied user) → rate limit → quota (per user and global) → audit pending row (refused if it cannot be written) → provider (unavailable, no fallback) → schema validation → final audit |
| 5 | Schema contract | Output must match the page contract and the section catalog; invalid output is refused, not repaired into HTML |
| 6 | Draft only | Output becomes a draft; never overwrites a live page or another author's draft |
| 7 | Zone policy | Non-human actors operate under a scoped permission allowlist; the protected spine is not writable |
| 8 | Prompt-injection screen | Assistant inputs are screened and outputs filtered before storage |

## Tests
Kill switch and gateway: 13 + 10 tests. Assistant: 10 tests.

Diagrams: [AI zone policy](../architecture/08-ai-zone-policy.md), [draft to publish](../architecture/09-draft-to-publish.md).
