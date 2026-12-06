# Logging and PII

PII (personally identifiable information) is data that identifies a person: email, IP address, name, message text. Blaskor's rule: errors and logs carry codes and hashes, never raw personal data.

## Rules
1. **Public errors are codes.** A filter maps every error to a short code; stack traces and messages stay server-side. 9 checks.
2. **Audit records are hashed.** Append-only; IP, session, email and username appear only as a keyed hash, never in the clear; no request bodies or tokens. Key layout is omitted.
3. **No audit, no action.** Login and page writes that cannot be audited are refused as unavailable.
4. **Assistant messages are redacted before storage.** Personal data patterns are removed from user messages before they are written to SQL. 10 tests.
5. **AI audit stores a prompt hash.** The final audit row of a generation stores outcome, provider, usage and the prompt's SHA-256, never the prompt text.
6. **Analytics are aggregate.** Stats tables store daily rollups and unique counts.

Decision record: [ADR-0011](../decisions/0011-errors-and-logs-never-carry-user-data.md).
