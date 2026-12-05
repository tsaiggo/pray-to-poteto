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

2. **Run a Systematic Entropy Sweep (No Hand-Wavy Sampling)**
   Do not grep 5 files, declare everything load-bearing, and walk away—nor settle for merging two 10-line helpers:
   - **Repo-wide reachability scan first**: When scoped to a repo/package, run an actual dead-code/unused-export/orphan-file sweep (`npx knip`, `ts-prune`, or a quick script checking imports across `git ls-files` from real entrypoints/routes/tests) plus a largest-files/duplicate-modules scan.
   - **Structural bloat**: dead files, unused exports, orphaned dependencies, dead feature flags, single-caller pass-through wrappers, pointless adapter interfaces, and legacy shims.
   - **Net-Negative Rule**: Real pruning must end **meaningfully net-negative in lines/files** (delete dead code and collapse needless layers in verified batches). Only skip deletion if a systematic sweep genuinely confirms zero safe dead weight—and cite the exact sweep output.

3. **Snap in Verifiable Units**
   - **Iron Guardrail**: Never delete load-bearing domain logic or error handling just to chase a 50% line-count target.
   - Inline or remove one logical cluster at a time, updating callers in the same step.
   - Re-run tests/typechecks after deletions to prove nothing broke.

4. **Report the Dust Count**
   - Summarize what was deleted or collapsed (files/lines/wrappers removed) and confirm exact verification commands that passed after the final edit.
