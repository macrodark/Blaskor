# ADR-0004: Kernel with isolated, installable modules

**Status:** Accepted

## Context

The admin bundles dozens of features (pages, media, users, billing, catalog verticals). In a monolithic admin a single exception in a rarely used screen can blank the whole interface.

## Decision

We will boot the admin from a small kernel that loads modules listed in a registry. Each module is loaded through a sandbox with a standard lifecycle. Every call into a module runs inside the sandbox; an error marks that module as failed and the kernel continues. Modules talk only through the event bus, whose listeners are isolated from each other. A protected spine (page editor, kernel, authentication) is never rewritten by modules; extensions go through a control matrix.

## Consequences

- A failing module degrades one screen, not the admin. Verified by a harness: 38 modules x 5 failure modes = 190 cases, 0 failures.
- Modules can be shipped in the catalog disabled and enabled per installation without code changes.
- The host API is a compatibility surface and must be versioned.
