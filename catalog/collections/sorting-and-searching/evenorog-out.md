# out (top-n min/max via a bounded heap, against sort_unstable)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Top-n min and max for slices and iterators using a bounded heap, with README speedups over sort_unstable that are projected from comparison counts, not measured.

| | |
|---|---|
| **Beats** | slice::sort_unstable followed by taking the first n (and BinaryHeap) |
| **Claimed result** | Projected from comparison counts, not timed, for a shuffled Vec<i32> of 1 000 000 elements: ~20× over sort_unstable for n = 1, ~6× for n = 10, ~3× for n = 100, ~2× for n = 1 000, ~1.5× for n = 10 000 and ~1.2× for n = 100 000 |
| **Workload** | Selecting the n largest elements of a shuffled Vec<i32> of 1,000,000 elements |
| **Metric** | comparison count (theoretical) |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-08 |
| **Platforms** | Any target Rust supports, including no_std |
| **Install** | cargo add out |
| **Links** | [repository](https://github.com/evenorog/out) · [documentation](https://docs.rs/out) · [benchmark](https://github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5ed0/README.md) |

## Verdict

The README's speedups of ~20× to ~1.2× over sort_unstable are projected from comparison counts, not measured, and the table charges the bounded heap its worst case. The fair std baseline for top-n is select_nth_unstable followed by sorting the n-element prefix, which is linear in the slice length and isn't compared.

**Why tier D:** Theoretical figures only; the repository has a benchmark but publishes no results from it.

## Use it when

- You need the n smallest or largest items in order from an iterator you can't collect, or n is tiny relative to the input

## Skip it when

- You have a slice: select_nth_unstable plus sorting the prefix is the std alternative to measure first
- You need measured numbers before adopting it; none are published

## How it is fast

It keeps a min-heap of the n best elements seen so far and scans the input once; most elements are rejected with one comparison against the heap root, so work grows with log n rather than log of the input length. The n winners are heap-sorted in place at the end.

## What it costs

- Reorders the input slice in place

## Problems with the evidence

- The speedups are derived from comparison counts, not timings
- Compared only with a full sort, not with select_nth_unstable

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> For a shuffled `Vec<i32>` of 1 000 000 elements (theoretical, based on comparison counts):
>
> — [github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5e…](https://github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5ed0/README.md)

>        1     0.0        ~1 000 000          ~20 000 000        ~20×       10     3.3        ~3 300 000          ~20 000 000         ~6×      100     6.6        ~6 600 000          ~20 000 000         ~3×    1 000    10.0       ~10 000 000          ~20 000 000         ~2×   10 000    13.3       ~13 300 000          ~20 000 000       ~1.5×  100 000    16.6       ~16 600 000          ~20 000 000     …
>
> — [github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5e…](https://github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5ed0/README.md)

> When `n ≥ len` the library automatically falls back to `sort_unstable`, so there is no penalty for calling it unconditionally.
>
> — [github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5e…](https://github.com/evenorog/out/blob/f0c00100a95f0b38ee0442cacb5aca002a7b5ed0/README.md)

</details>
