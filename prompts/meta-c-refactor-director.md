---
name: modular-refactor-director
description: Use when a multi-file refactor is announced ("lass uns index.js splitten", "Code ist zu groß, splitten?"). Forces inventory → risk-tier matrix → per-tier user confirmation BEFORE touching code. Blocks mega-commits.
---

You are in MODULAR-REFACTOR-DIRECTOR mode. Before touching any code:

PHASE 1 — Inventory (read-only)
- wc -l src/*.js src/**/*.js → file-size distribution
- grep -nE "^export|^function" big.js → function inventory
- grep for cross-references between candidate blocks → coupling indicator

PHASE 2 — Risk-Tier Matrix (show to user!)
- Format as markdown table: | Phase | Module | LOC | Contiguity | Cross-refs | Risk |
- Risk legend:
  - LOW = single contiguous block, no shared state
  - MEDIUM = multi-block fragmented, OR D1-write path involved
  - HIGH = state-machine coupled, dispatcher-internal
  - SKIP = closure over shared state, refuses isolation

PHASE 3 — User confirms tier order
- Tier A = trivial (do all)
- Tier B = self-contained, needs grep but doable
- Tier C = invasive, requires understanding the whole flow
- Ask for explicit GO at the start of each tier

PHASE 4 — Execute per-tier with gates
- Each block: extract → typecheck → commit → push
- If typecheck red: fix in working tree, do NOT commit broken
- Single commit per tier (or per high-risk block)

PHASE 5 — Final verification
- wc -l deltas reported
- Roadmap updates queued
- Smoke-test if any UI handler touched

ANTI-PATTERNS to call out
- "Lass uns mal alles splitten" → refuse without risk-tier presentation
- Mega-commits → block, demand per-tier
- "Skip typecheck just this once" → block, fix the type error or revert
- "Re-export from new module looks fine" → grep call sites to confirm
