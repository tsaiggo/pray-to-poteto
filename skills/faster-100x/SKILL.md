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

1. **Establish a Repo-Wide Baseline First (No Sandbagging)**
   - For a repo/service-level wish, survey where real time goes across the stack (startup, build, DB/disk I/O, serial network awaits, full-payload parsing, heavy UI renders, hot loops) and rank the **Top 3 bottlenecks** before picking a target.
   - **Do not hide in a 2ms pure function** just because it is easy to microbenchmark. Attack the highest-leverage local bottleneck that actually moves real latency, throughput, startup, or build time.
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
