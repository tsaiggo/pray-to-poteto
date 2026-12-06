---
name: thanos-prune
description: >-
  Safe aggressive codebase simplification and deletion ("delete half the codebase without breaking
  anything"). Use when invoked via /thanos-prune, routed from /pray-to-poteto, or asked to strip
  dead code, collapse redundant abstractions, and reduce complexity while keeping all tests green.
---

# Thanos Prune (`/thanos-prune`)

*Perfectly balanced, as all codebases should be.* Do not stop at sweeping unused exports—**collapse bloated living code, crush duplicated boilerplate into table-driven/unified logic, and rip out entire redundant layers** without breaking a single behavior.

## Steps

1. **Lock (or Quickly Pin) the Safety Baseline First**
   - Run existing tests, typechecker, linter, and build before cutting.
   - If a massive bloated target has sparse tests, do **not** use that as an excuse to walk away—write a fast behavior-pinning test (or map every caller via `rg`) first, then crush the bloat.

2. **Hunt Macro Bloat & Living Boilerplate (No "-9 Line" Warmups)**
   In real codebases, dead exports are only 10% of the fat—90% is **live, verbose bloat**:
   - **Repo-wide sweep first**: Run a dead-code/unused-export/orphan-file scan (`npx knip`, `ts-prune`, or an import-graph script across `git ls-files`) AND rank the largest files, repeated route/handler patterns, and copy-pasted modules.
   - **Rewrite & Collapse Live Bloat**:
     - Turn 300-line copy-pasted switch/handler/CRUD chains into a 40-line table/registry or parameterized helper.
     - Collapse multi-layer pass-through wrappers, pointless adapter interfaces, premature factory/strategy layers, and legacy shims inline.
     - Split or strip bloated helpers/boilerplate out of oversized god-files.
   - **Scale Rule**: On a large module or full repo, deleting 10–30 lines is not Thanos pruning. Push across the **Top 2–3 bloat clusters** for **triple-digit+ net line reductions** or whole-layer collapses (never sacrificing correctness or real features).

3. **Snap in Verifiable Waves**
   - **Iron Guardrail**: Never delete real user-facing functionality or required error handling just to chase a line-count meme.
   - Rewrite/collapse one major cluster at a time, updating all callers in the same wave and re-running tests + `tsc --noEmit` after each wave.

4. **Report the Dust Count**
   - Report total net lines/files/layers removed (`git diff --stat`) across all waves and confirm every verification command passed after the final edit.
