# ADR-0001: Record architecture decisions

**Status:** Accepted

## Context

Decisions were spread across commit messages and deploy logs. A new contributor could not tell why a constraint exists, and therefore could not tell whether it is still safe to change.

## Decision

We will keep one short, numbered record per architecturally significant decision in `decisions/`, using the Context / Decision / Consequences format described by Michael Nygard (2011). Records are never renumbered; a reversed decision is marked *Superseded* and kept.

## Consequences

- The reason behind a constraint survives staff and tooling changes.
- Each record must be cheap to write; long documents are not kept up to date.
- Records describe decisions, not implementation; they contain no secrets or tenant data.
