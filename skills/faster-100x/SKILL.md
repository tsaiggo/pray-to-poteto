---
name: faster-100x
description: >-
  Order-of-magnitude performance audit and optimization skill ("make this 100x faster").
  Use when invoked via /faster-100x, routed from /pray-to-poteto, or asked for aggressive
  latency, throughput, or algorithmic speedups with Amdahl's Law honesty and real benchmarks.
---

# Make This 100x Faster (`/faster-100x`)

Aim for **order-of-magnitude** speedups ($10\times$–$100\times$), never cosmetic micro-optimizations—while obeying physics, Amdahl's Law, and correctness.

## Steps

1. **Establish a Repo-Wide Baseline First (Attack Rank #1 & #2, Never Retreat to #3)**
   - For a repo/service-level wish, survey where real time goes across the stack (startup, build, DB/disk I/O, serial awaits in loops, per-item model/API calls, full-payload parsing, heavy UI renders) and rank the **Top 3 bottlenecks**.
   - **No excuses, no retreating to safe side-quests**: Do not spot serial I/O, `fsync` loops, DB N+1s, or per-item inference as #1/#2, wave them away as "too risky / architectural," and go rewrite a 2ms string helper. **Actually batch, parallelize, cache, or re-architect Rank #1 (and Rank #2 if time/tests allow)** while preserving ordering, crash-recovery, and correctness under tests.
   - Only skip Rank #1 if an empirical check proves an unbreakable external wall (external API rate limit, external RTT, hardware limit)—never out of timidity. If tests are thin around Rank #1, add a verification test first, then hit it hard.
   - Run a benchmark, timing check, or profiler first and record exact baseline numbers. Never guess timings.

2. **Hunt Order-of-Magnitude Bottlenecks**
   Check in priority order:
   - **Algorithmic complexity**: $O(n^2) \to O(n)$ or $O(1)$ via indexing, hashing, sorting once, or streaming.
   - **I/O amplification**: N+1 queries, chatty sequential awaits that can be batched or parallelized, missing indexes, redundant network calls.
   - **Work elimination**: Caching/memoizing pure computations, avoiding repeated JSON/regex parsing inside loops, short-circuiting early.
   - **Allocation & layout churn**: Avoiding large intermediate copies, streaming instead of buffering whole payloads.

3. **Apply the Amdahl Honesty Gate**
   - If an external API, disk fsync, or single-row network RTT caps maximum speedup at e.g. $2\times$ or $5\times$, **state the exact bottleneck and theoretical ceiling** explicitly. Do not invent fake $100\times$ claims or suggest unsafe shortcuts that corrupt data.

4. **Implement & Verify**
   - Make the cleanest high-leverage change (keep code readable).
   - Run the existing test suite to confirm identical behavior/outputs.
   - Re-run the benchmark/timing check after the final edit and report exact before/after numbers (or explain clearly if only static analysis was possible).
