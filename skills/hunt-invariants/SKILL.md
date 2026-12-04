---
name: hunt-invariants
description: >-
  Surface implicit invariants and either enforce/prove them or construct concrete counterexamples
  ("find all implicit invariants, formally prove them or find counterexamples"). Use when invoked
  via /hunt-invariants, routed from /pray-to-poteto, or auditing state machines, concurrency,
  parsers, auth, or business logic for hidden assumptions.
---

# Hunt Implicit Invariants (`/hunt-invariants`)

Every production outage hides inside an assumption the code depended on without enforcing. Find those silent assumptions, prove them, or break them with a concrete counterexample.

## Steps

1. **Inventory Implicit Assumptions**
   Read the target code and list every unstated rule it relies on for correctness:
   - **Data shape & domain**: Non-empty collections, unique IDs, sorted order, valid ranges, non-NaN/non-negative numbers, normalized Unicode/case/timezones.
   - **Temporal & state ordering**: Must call `init()` before `run()`, monotonically increasing timestamps, single-use transitions.
   - **Concurrency & retries**: Non-atomic read-modify-write, shared mutable state, out-of-order callbacks, duplicate delivery.
   - **Trust boundaries**: Unvalidated external JSON, partial writes, integer overflow, precision loss.

2. **Prove or Break Each Invariant**
   - **Try to break it first**: Construct a **minimal concrete counterexample** (exact input value, call sequence, or race interleaving) that causes silent corruption, panic, or wrong output.
   - **Try to verify/prove it**: If the repo has formal/static tools (strict type system checks, Z3, Kani, TLA+, fuzzers), run them; otherwise write a quick reproducer test/script to confirm whether a counterexample actually triggers.

3. **Enforce What Must Hold**
   For each broken or fragile invariant, propose or apply structural hardening:
   - Parse and validate at system boundaries; make illegal states unrepresentable in types.
   - Add explicit assertions/guards or state-machine transitions for invariants that types cannot express.
   - Keep pure internal logic free of redundant defensive clutter once boundaries enforce the invariant.

4. **Report Findings Clearly**
   For each invariant, report:
   - **Invariant**: What the code assumes.
   - **Status**: `Proven / Enforced` or `Counterexample Found`.
   - **Counterexample / Evidence**: Exact failing input or type-level proof.
   - **Fix**: Structural change or test added (and verification status).
