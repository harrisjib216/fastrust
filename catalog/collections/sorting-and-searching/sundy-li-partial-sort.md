# partial_sort (C++ std::partial_sort for slices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Heap-based partial sort for slices: 12x faster than a full sort_unstable for the top 20 of 10,000, but slower than a full sort from about the top 20%.

| | |
|---|---|
| **Beats** | slice::sort_unstable and slice::sort on the whole slice, and select_nth_unstable followed by sort_unstable of the prefix |
| **Claimed result** | 10,000 random u64, criterion medians: partial sort limit 20 5.3565 µs (the README marks it 1.6x faster than nth_select sort at 8.6123 µs); limit 200 15.749 µs; limit 2000 112.07 µs; limit 10000 222.58 µs; std sort 82.108 µs; sort_unstable 65.355 µs; BinaryHeap heapsort 242.09 µs. Against sort_unstable that is 12.2x faster at 20, 4.1x faster at 200, 1.7x slower at 2000 and 3.4x slower for the whole slice (derived from page data). |
| **Workload** | Partially sorting a freshly generated Vec of 10,000 random u64 (seeded StdRng) so the first k elements are the smallest in order, k = 20, 200, 2000 and 10000 |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 5950X 16-Core Processor |
| **OS** | Arch Linux, kernel 6.8.7 |
| **Toolchain** | criterion 0.5.1; rustc version not stated |
| **Measured** | 2024 |
| **Last commit** | 2025-09-22 |
| **Platforms** | Any Rust target |
| **Install** | cargo add partial_sort |
| **Links** | [repository](https://github.com/sundy-li/partial_sort) · [documentation](https://docs.rs/partial_sort) · [benchmark](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/README.md) |

## Verdict

It wins only when the sorted prefix is small: for the top 20 of 10,000 u64 it took 5.3565 µs, 1.6x faster than select_nth_unstable plus a sort and 12x faster than a full sort_unstable. At the top 2,000 it took 112.07 µs, slower than sorting all 10,000 with sort_unstable (65.355 µs), and a full partial sort was 3.4x slower.

**Why tier C:** First-party criterion run with the bench code in the repository and the CPU and kernel shown, but no rustc version, so it is unclear which std sort implementation it ran against.

## Use it when

- Top-k ordering with k in the tens or low hundreds of a large slice (LIMIT queries, leaderboards)

## Skip it when

- k is more than a few percent of n: at k = 2,000 of 10,000 a full sort_unstable was already faster
- You do not need the prefix in order: select_nth_unstable alone is enough

## How it is fast

Like C++'s std::partial_sort it builds a max-heap of the first k elements, sifts each remaining element through it when it beats the heap top, then sorts the heap: O(n log k) instead of O(n log n), which wins only while k is small.

## What it costs

- Heap-based, so the cost grows quickly with k and it falls behind std's sorts at large k
- Not stable: equal elements may be reordered

## Problems with the evidence

- One size (10,000) and one key type (u64), random input only
- The rustc version is not stated; std's sort and sort_unstable were replaced by driftsort and ipnsort in Rust 1.81 (September 2024), and the kernel shown is from April 2024
- The README's 1.6x compares against select_nth_unstable plus sort, not against a full sort

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Linux arch 6.8.7-arch1-1 #1 SMP PREEMPT_DYNAMIC Wed, 17 Apr 2024 15:20:28 +0000 x86_64 GNU/Linux
>
> — [github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced698…](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/README.md)

> model name      : AMD Ryzen 9 5950X 16-Core Processor
>
> — [github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced698…](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/README.md)

> nth_select sort 10000 limit 20          time:   [8.6016 µs 8.6123 µs 8.6236 µs] partial sort 10000 limit 20             time:   [5.3522 µs 5.3565 µs 5.3610 µs]   // 1.6x faster partial sort 10000 limit 200            time:   [15.736 µs 15.749 µs 15.763 µs] partial sort 10000 limit 2000           time:   [111.97 µs 112.07 µs 112.18 µs] partial sort 10000 limit 10000          time:   [219.21 µs 222.…
>
> — [github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced698…](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/README.md)

> let (p, _, _) = v.select_nth_unstable(20 - 1);                 p.sort_unstable();
>
> — [github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced698…](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/benches/sort.rs)

> b.iter_batched_ref(             || create_vec::<u64>(n),             |v| v.sort_unstable(),
>
> — [github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced698…](https://github.com/sundy-li/partial_sort/blob/83196b16020279c444e20bdced69822347c984cb/benches/sort.rs)

</details>
