# Run summary — revision 569a37c

Run on 2026-12-06, 10:59–11:09 AM ET, Node 24, `node --test`. The lines below are the runner's own summary output, copied unchanged. Test names are paraphrased so they do not expose internal identifiers.

```text
ℹ tests 944
ℹ suites 0
ℹ pass 942
ℹ fail 0
ℹ cancelled 0
ℹ skipped 2
ℹ todo 0
test exit 0
```

Module independence run: `modules=38 cases=190 fail=0`.

## Core-loop handoff tests (all passed)

| Test | What it proves |
|---|---|
| Generator → editor | A mocked model answer becomes a valid page draft with tenant scope; edit, save and reopen keep every section |
| Safe failure | Thrown error, provider down, non-JSON, bad schema or validation failure each give a clean error with nothing stored; with the switch off the route refuses; the editor still edits an existing page |
| Every page-contract fixture | Source, version, tenant scope and flow survive import → read → editor → save |
| Local simulator | Simulator pages (zero network) take the same path |

## Skipped (2)

- The deploy-package check: the package is not present on the test machine.
- The renderer byte-identity check, marked skip. It belongs to the roadmap step "Editor identical to the live page" (Partial).

The full log stays with the private repository.
