# ADR-0010: Deploy from a clean package with a recorded rollback point

**Status:** Accepted

## Context

A deploy that uploads static files without the server functions leaves the API unavailable. That is detectable only if the deploy output and the live behavior are checked, not assumed.

## Decision

We will deploy only a clean package built from the deployable tree (static assets and server functions), verified by a precheck that refuses tests, scripts, docs, TypeScript configs, declaration files and internal evidence folders. Before each deploy the current production deploy is recorded as the rollback point and its package kept. The deploy command runs with an absolute working directory and its output must list the uploaded Functions bundle, otherwise the deploy is rolled back immediately. After deploy, scripted live checks run (unauthenticated `401`s, forged cookie `401`, zero `5xx`, asset hashes equal to the package). Database migrations are additive only (`CREATE ... IF NOT EXISTS`); old databases are kept.

## Consequences

- Rollback is a redeploy of a known-good package; no rebuild under pressure.
- A code rollback never requires a data rollback.
- The full test suite must report zero failures before deploy; exceptions are logged as such.
