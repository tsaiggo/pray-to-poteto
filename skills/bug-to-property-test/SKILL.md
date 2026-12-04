---
name: bug-to-property-test
description: >-
  Convert fixed bugs and git fix history into property-based tests ("turn every bug we've ever fixed
  into a property test"). Use when invoked via /bug-to-property-test, routed from /pray-to-poteto,
  or asked to harden a bug fix or commit history with invariant-driven generative tests.
---

# Bug to Property Test (`/bug-to-property-test`)

Example-based unit tests only prove one input stopped failing. Convert each fixed bug into a **general property** that catches the entire bug class.

## Steps

1. **Gather Bug Evidence**
   - Inspect the current bug fix, diff, or recent fix commits (e.g. `git log --grep='fix' -n 20 --oneline`, or `git show <sha>`).
   - Identify the exact root cause—not just the symptom—of each bug being hardened.

2. **Lift the Bug to a Universal Property**
   Map the failure mode to one or more general invariants:
   - **Round-trip**: `decode(encode(x)) == x` (parsers, serializers, formatters)
   - **Idempotency**: `f(f(x)) == f(x)` (normalizers, retries, migrations, cleanups)
   - **Conservation / Bounds**: Totals, lengths, permissions, or balance sums stay invariant
   - **Monotonicity / Ordering**: Timestamps, versions, or sorted outputs preserve order
   - **Differential / Oracle**: Optimized implementation matches a simple naive reference on arbitrary inputs
   - **State Machine**: Random valid action sequences never reach an illegal state

3. **Write Executable Property Tests**
   - Use the project's existing test framework and PBT library when present (`fast-check`, `hypothesis`, `proptest`, `quickcheck`, `jqwik`, `rapid`/`testing/quick`).
   - If no PBT library is installed, write deterministic seed-reproducible generative test loops using the existing test runner rather than installing heavy dependencies unasked.

4. **Verify Anti-Tautology**
   - Confirm the property test passes on the current fixed code.
   - Mentally or empirically verify (e.g. against the unfixed logic or a temporary mutation/reproducer) that the property actually fails on the original bug—never write a vacuous property that always passes.
