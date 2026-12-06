# Run summary — desktop client, revision ebaf0e0

The desktop client is a separate private repository. Both runs below were made on 2026-12-06 on revision `ebaf0e0` and are the runners' own summary lines, copied unchanged. Test names are paraphrased.

## Node (`node --test`, Node 24, no dependencies; Linux, 2026-12-06 3:03 PM ET)

```text
ℹ tests 46
ℹ suites 0
ℹ pass 46
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
test exit 0
```

| Group | Tests | What it covers |
|---|---|---|
| Logic: URL and navigation rules | 6 | Origin-only base URL, `https` required, `http` only for local hosts, section URL build and parse, navigation limited to one origin |
| Logic: idle and settings | 9 | 10-minute default, expiry once, activity resets, 1–120 limits, base URL precedence, one bad setting does not affect the other |
| Logic: section catalog | 5 | Catalog equals the recorded admin list, order, one broken catalog fails in isolation |
| Logic: session and sign-up classification | 12 | Valid, expired, malformed and error answers; sign-up allowlist closed unless listed; the Swift mirror uses the same path and messages |
| Source rules: no native API client | 3 | No native HTTP client, no native request aimed at the API, in-page requests are same-origin, logout has a 2-second cap |
| Source rules: project | 9 | Bundled JSON equals the shared JSON, no third-party dependencies or imports, memory-only web data store, only the existing logout endpoint, no own sign-in or code handling, no pasted secrets, no hard-coded section routes, one production host |
| Repository hygiene | 2 | Rules about what the client repository may contain |

## Swift (`swift test`, macOS on Apple silicon, Swift 6.4, clean checkout; 2026-12-06 3:04 PM ET)

```text
Test Suite 'BlaskorDeskCoreTests.xctest' passed
	 Executed 12 tests, with 0 failures (0 unexpected)
Test Suite 'All tests' passed
	 Executed 12 tests, with 0 failures (0 unexpected)
```

5 core tests (catalog, base URL, URL build and parse, idle default, base URL precedence) and 7 session and sign-up classification tests. These cover the pure logic only; no test starts the app window.

## Not covered by any run
A valid sign-in inside the app, the "session ended" screen, the idle close and the page editor inside the web view, notarization. See [desktop client](../architecture/14-desktop-client.md).
