# Erdős Problem 633 (Soifer): Simili-cuttability of Every Triangle

Standalone Lean 4 / Mathlib formalization of `Erdos633.IsSimiliCuttable.of_ne_zero_two_three_five` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/11075412670e189a6584d65ed881311e1290f5a9/FormalConjectures/ErdosProblems/633.lean).

## Theorem

For every non-degenerate triangle `T : Triangle ℝ ℝ²` and every natural number `n ∉ {0, 2, 3, 5}`, `T` can be partitioned into `n` mutually similar triangles whose interiors are pairwise disjoint and whose closed interiors cover `T.closedInterior`.

## Structure

- `Challenge.lean`: verbatim definition `Erdos633.IsSimiliCuttable` and target statement `Erdos633.IsSimiliCuttable.of_ne_zero_two_three_five`.
- `Solution.lean`: zero-`sorry` proof via explicit barycentric homotheties (`piece2m` for `2m`, `m ≥ 2`, and 1-to-4 subdivision `isSimiliCuttable_add_three`).
- `comparator.json`: Palomar Comparator configuration (`propext`, `Quot.sound`, `Classical.choice`).
- `formalization.yaml`: Palomar v0.4 provenance and metadata.

## Verification

```bash
lake exe cache get && lake build
lake comparator --config comparator.json
```
