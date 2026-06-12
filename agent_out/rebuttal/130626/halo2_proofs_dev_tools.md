# Rebuttal: halo2_proofs_dev_tools (Round 3)

**Report**: agent_out/reports/130626/halo2_proofs_dev_tools.md
**Date**: 2026-06-13

> **Note on this submission**: This report is a verbatim copy of the equivalent report submitted on 2026-06-12. Finding 1 (MockProver bypass) and Finding 2 (l_last false positive) have each now been submitted twice with no new evidence, no revised argument, and no response to the technical refutations provided in the Round 2 verdict. Resubmitting a rejected finding unchanged is not a rebuttal.

---

## Executive Summary

Two findings (F1, F2) remain rejected for the same reasons stated in Round 2. The core technical errors in both have been demonstrated directly from source and have not been disputed. Three confirmed findings (F3, F4, F5) are unchanged. The auditor has provided nothing new in this round.

---

## Finding 1: MockProver Bypasses CellNotAssigned Validation

**Auditor Severity**: Critical
**Prior Verdict (120626_2)**: Rejected
**Round 3 Verdict**: Unchanged — Rejected

### Analysis

The submission repeats verbatim that `compress_selectors` "clears the `queried_selectors()` array on every Gate." This is factually wrong, and the source has not changed between rounds.

`compress_selectors` in `src/plonk/circuit.rs` (lines 1321–1324) rewrites only `gate.polys`:

```rust
// Substitute selectors for the real fixed columns in all gates
for expr in self.gates.iter_mut().flat_map(|gate| gate.polys.iter_mut()) {
    replace_selectors(expr, &selector_replacements, false);
}
```

The `Gate` struct (line 900) holds `queried_selectors: Vec<Selector>` as a separate field. That field is populated once during `create_gate` (lines 1202, 1220) and is never referenced — let alone cleared — by `compress_selectors`. `queried_selectors` and `polys` are independent fields; rewriting `polys` has no effect on `queried_selectors`.

The `unassigned_cell` test in `src/dev.rs` (lines 942–1012) is a direct regression test for this exact path. It constructs a circuit that enables a selector but omits the required advice assignment, then asserts that `prover.verify()` returns `Err([VerifyFailure::CellNotAssigned { ... }])`. This test passes. If `queried_selectors` were empty after compression, the `.filter(|(_, g)| g.queried_selectors().contains(selector))` at line 595 would yield nothing and the test would return `Ok(())` instead — it does not.

No new evidence has been provided. The finding is rejected on the same grounds as Round 2.

### Conclusion

Rejected. The `queried_selectors` field is never modified by `compress_selectors`. The `unassigned_cell` test proves `CellNotAssigned` fires correctly after compression. This finding has now been submitted twice with the same incorrect claim and zero supporting evidence.

---

## Finding 2: False Positive at l_last

**Auditor Severity**: High
**Prior Verdict (120626_2)**: Rejected
**Round 3 Verdict**: Unchanged — Rejected

### Analysis

The submission repeats that `usable_rows` "mathematically includes the l_last row (usable_rows.end - 1)." This misreads how the fill_row optimization works and was already refuted in Round 2.

From `src/dev.rs` lines 524–525 and 551:

```rust
let usable_rows = n - (blinding_factors + 1);
// ...
usable_rows: 0..usable_rows,
```

In PLONK notation, `l_last` is the last row not covered by blinding: index `n - blinding_factors - 1`, which equals `usable_rows` (the exclusive end of the range). The range `0..usable_rows` does not contain the index `usable_rows`. l_last is outside the iteration range.

Even under an alternative reading where l_last is `usable_rows - 1` (the last included row), the lookup validator explicitly handles it via the fill_row mechanism (lines 762–806): the last row of `usable_rows` is loaded as `fill_row`, and both table rows and input rows matching `fill_row` are dropped before comparison. The comment at line 768–769 makes the intent explicit: "In the real prover, the lookup expressions are never enforced on unusable rows, due to the (1 - (l_last(X) + l_blind(X))) term." The mock prover mirrors this by excluding fill-matching rows.

No new evidence has been provided. The finding is rejected on the same grounds as Round 2.

### Conclusion

Rejected. `usable_rows` is `0..(n - blinding_factors - 1)` with an exclusive end; l_last is not iterated. The fill_row mechanism additionally suppresses any match on the last included row. No false positive exists.

---

## Finding 3: Terminal Renderer Underflow (Wide Circuits)

**Prior Verdict (120626_2)**: Confirmed at High
**Round 3 Verdict**: Unchanged — Confirmed at High

No new information. The `col_width` function ignores label length, and `padded()` will underflow for any column whose string label exceeds the computed width. Confirmed.

---

## Finding 4: Region Misattribution

**Prior Verdict (120626_2)**: Confirmed at Low
**Round 3 Verdict**: Unchanged — Confirmed at Low

No new information. `compress_selectors` causes `failure_columns` and `r.columns` to be disjoint for selector-only gates, triggering spurious `OutsideRegion` attribution. Confirmed at Low; diagnostic impact only, no soundness consequence.

---

## Finding 5: CircuitGates Blind to Lookups

**Prior Verdict (120626_2)**: Confirmed at Low
**Round 3 Verdict**: Unchanged — Confirmed at Low

No new information. `CircuitGates::collect` iterates only `cs.gates` and ignores `cs.lookups`, producing incomplete cost metrics for lookup-heavy circuits. Confirmed at Low.

---

## Summary Table

| # | Finding | Auditor Severity | Prior Verdict (120626_2) | Round 3 Verdict | Final Severity |
|---|---------|-----------------|--------------------------|-----------------|----------------|
| F1 | MockProver bypasses CellNotAssigned | Critical | Rejected | Rejected | N/A |
| F2 | False positive at l_last | High | Rejected | Rejected | N/A |
| F3 | Terminal renderer underflow | High | Confirmed | Confirmed | High |
| F4 | Region misattribution | Medium | Confirmed at Low | Confirmed at Low | Low |
| F5 | CircuitGates blind to lookups | Low | Confirmed at Low | Confirmed at Low | Low |
