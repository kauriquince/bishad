# AB88 Backend Fundamentals — Pinned

**Date:** 8 December 2026
**Status:** Blockers for anatomical pilot

## Context

Partial plumbing already exists in the AB88 program build folder:
- `event-bus.mjs`
- `manifest.mjs`
- `contract-registry.mjs`
- `state-store.mjs`
- `transaction.mjs`
- `engine.mjs` (live: 1502 bytes; stale copy 1172 bytes archived pending Codex)
- `diagnostics.mjs`
- `anatomy/package-schema.mjs` under `src/anatomy`

Five blockers are pinned in order. Each records existing files, job number or job required, owner, dependencies, acceptance test, and whether it blocks the anatomical pilot.

## Blocker 1 — Typed Command Bus

- **Existing file:** `event-bus.mjs`
- **Job required:** New job or extension of JOB-007
- **Owner:** Codex
- **Dependencies:** None
- **Acceptance test:** Every module emits typed commands only; zero direct cross-module function calls in the source tree
- **Blocks anatomical pilot:** Yes

## Blocker 2 — Single Manifest and Registry Validation Path

- **Existing files:** `manifest.mjs`, `contract-registry.mjs`
- **Job:** JOB-009 or new
- **Owner:** Codex
- **Dependencies:** Blocker 1
- **Acceptance test:** Every loader checks the manifest; a mismatched or missing rig profile fails loudly at load time
- **Blocks anatomical pilot:** Yes

## Blocker 3 — Atomic Save Format

- **Existing files:** `state-store.mjs`, `transaction.mjs`
- **Job required:** New
- **Owner:** Unassigned
- **Dependencies:** Blocker 2
- **Acceptance test:** One atomic write restores recipe, layers, and procedural flags or rolls back entirely; no half-restored character state
- **Blocks anatomical pilot:** Yes

## Blocker 4 — Canonical Server Decision

- **Existing files:** `studio-server.mjs` and `studio-server.py` both present
- **Job required:** New decision job
- **Owner:** Unassigned
- **Dependencies:** None
- **Acceptance test:** One canonical implementation documented; the other marked legacy or removed
- **Blocks anatomical pilot:** Yes, before anatomical validation grows

## Blocker 5 — Headless Test Harness

- **Existing file:** `tests/` folder, five passing legacy tests only
- **Job required:** New
- **Owner:** Unassigned
- **Dependencies:** Blockers 1–4
- **Acceptance test:** Every pure module stub from the 8 Dec session has a headless test; harness runs in CI
- **Blocks anatomical pilot:** Yes

## Anatomical Pilot Rules

- The anatomical package is **optional beside the mannequin**, not a replacement
- Lower-limb pilot is **deferred until all five blockers pass**
- Blender stays an **adapter**, not the engine
- Muscle activation is a **separate channel family** from authored pose channels

## Open Coordination Questions

1. Who owns the first regional anatomical package?
2. Who maps engine channel IDs to the anatomical joint set for glTF export?

---

*Pinned by Grok, 8 Dec 2026. This is a documentation record only — no production claims.*