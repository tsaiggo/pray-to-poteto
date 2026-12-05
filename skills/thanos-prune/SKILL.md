---
name: thanos-prune
description: >-
  Safe aggressive codebase simplification and deletion ("delete half the codebase without breaking
  anything"). Use when invoked via /thanos-prune, routed from /pray-to-poteto, or asked to strip
  dead code, collapse redundant abstractions, and reduce complexity while keeping all tests green.
---

# Thanos Prune (`/thanos-prune`)

*Perfectly balanced, as all codebases should be.* Aggressively cut dead weight, speculative abstractions, and redundant layers—without breaking a single behavior.

## Steps

1. **Lock the Safety Baseline First**
   - Run existing tests, typechecker, linter, and build before deleting anything.
   - If no automated tests cover the target area, verify all callers/imports/entry points via search (`rg`) and state the coverage gap clearly before touching shared code.

2. **Audit Entropy Top-Down (Repo Before Micro-Helpers)**
   Look for meaningful mass to cut—not just trivial 10-line helper deduplication:
   - **Macro targets first** (when scoped to a repo/package): largest files, orphaned files/routes/pages, unused exports, dead feature flags, whole legacy compatibility layers, and unused dependencies.
   - **Structural bloat**: single-caller pass-through wrappers, pointless adapter interfaces, premature factory/strategy layers, and over-defensive fallbacks for impossible internal states.
   - **Anti-cop-out rule**: A refactor that ends with **net-positive lines** (`+N` > `-M`) is *not* Thanos pruning. Either cut real dead weight cleanly (net negative lines, meaningfully fewer concepts) or, if everything remaining is genuinely load-bearing, prove it and surface a verified deletion-candidate map rather than claiming a tiny extraction as a prune.

3. **Snap in Verifiable Units**
   - **Iron Guardrail**: Never delete load-bearing domain logic or error handling just to chase a 50% line-count target.
   - Inline or remove one logical cluster at a time, updating callers in the same step.
   - Re-run tests/typechecks after deletions to prove nothing broke.

4. **Report the Dust Count**
   - Summarize what was deleted or collapsed (files/lines/wrappers removed) and confirm exact verification commands that passed after the final edit.
