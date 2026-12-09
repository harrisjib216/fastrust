# flat-veb

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Allocation-free van Emde Boas tree for bounded integers, said to be about 10x faster than BTreeSet on predecessor queries, I/O included.

| | |
|---|---|
| **Beats** | std::collections::BTreeSet |
| **Claimed result** | about 10 times faster than BTreeSet on tests from the Library Checker predecessor problem, including IO |
| **Workload** | Library Checker predecessor_problem test cases (insert, remove, contains, next, prev on integers) |
| **Metric** | Total run time including I/O |
| **Measured** | 2022-07 |
| **Last commit** | 2022-08-30 |
| **Platforms** | Any (pure Rust) |
| **Install** | cargo add flat-veb |
| **Links** | [repository](https://github.com/Hegdahl/flat-veb) · [documentation](https://docs.rs/flat-veb) · [benchmark](https://github.com/Hegdahl/flat-veb/blob/68faf7014a2e3899a09a52fe0dd12ac0c5e28f88/README.md) |

## Verdict

The only figure is "about 10 times faster than BTreeSet" on Library Checker predecessor-problem tests, and the author notes it includes I/O and that better benchmarks are needed; no timings are published. A van Emde Boas tree does answer successor queries in O(log log U), but at fixed memory of O(U) (over 2 MB for 24-bit keys even when empty), so the gain is plausible only for dense small-universe integer sets.

**Why tier D:** A single directional multiplier from the author, measured with I/O included, and no numbers or harness published.

## Use it when

- Heavy successor/predecessor queries over integers below 2^24 or so, where a fixed multi-megabyte table is acceptable

## Skip it when

- Sparse sets or wide keys: memory is O(U), not O(n)
- You need ordered iteration over arbitrary types or range APIs

## How it is fast

A van Emde Boas layout with no heap indirection: operations take O(log log U) steps over a flat, fixed-size structure sized for the key width, instead of O(log n) B-tree node searches.

## What it costs

- O(U) memory regardless of how many elements are stored
- Integers only, with a fixed bit width chosen by type

## Problems with the evidence

- No published timings; the 10x includes I/O
- Author: "Better benchmarks are needed."
- prev() is documented with the same text as next()

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> `VEBTree` is about 10 times faster than `BTreeSet` on tests downloaded from <https://judge.yosupo.jp/problem/predecessor_problem>, but this includes IO, which is probably a significant amount of the time spent for the `VEBTree`. Better benchmarks are needed.
>
> — [github.com/Hegdahl/flat-veb/blob/68faf7014a2e3899a09a52fe0dd12ac0c5…](https://github.com/Hegdahl/flat-veb/blob/68faf7014a2e3899a09a52fe0dd12ac0c5e28f88/README.md)

> // using over 2 MB while empty, but the size
>
> — [github.com/Hegdahl/flat-veb/blob/68faf7014a2e3899a09a52fe0dd12ac0c5…](https://github.com/Hegdahl/flat-veb/blob/68faf7014a2e3899a09a52fe0dd12ac0c5e28f88/README.md)

</details>
