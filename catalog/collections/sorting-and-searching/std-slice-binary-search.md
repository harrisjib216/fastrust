# std slice::binary_search with conditional moves and a fixed loop count (Rust 1.76 and 1.82)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.76 std's binary_search updates its bounds with conditional moves instead of branches: about 2x faster on cache-resident slices, 30% on 1M elements.

| | |
|---|---|
| **Beats** | slice::binary_search_by up to Rust 1.75, which branched three ways on each comparison (Less, Greater, or return on Equal) in a while left < right loop |
| **Claimed result** | Branchless bounds update vs the three-way branch, random lookups with 50% hits: L1-sized slice 21.00 ns vs 43.00 ns; L2-sized 34.00 ns vs 64.00 ns; L3-sized 92.00 ns vs 132.00 ns; with duplicates 14.00 vs 25.00, 23.00 vs 42.00, 63.00 vs 108.00 ns; worst case 9.00 vs 10.00, 16.00 vs 16.00, 29.00 vs 33.00 ns. The later fixed-loop-count rewrite: 'significantly improves performance', no numbers. |
| **Workload** | library/core's binary_search benches: a sorted Vec of 1,000, 10,000 or 1,000,000 usizes (sized for L1, L2 and L3 cache), looked up with LCG-generated keys so half hit and half miss; a variant where keys map to i / 16 so runs of 16 duplicates appear; and a worst case of all zeros with one 1 at the end, searching for 1. |
| **Metric** | time per lookup |
| **Hardware** | not stated |
| **Toolchain** | Nightly std with and without PR #117722 (November 2023) |
| **Measured** | 2023-11 |
| **Platforms** | All targets; the conditional-move form helps where the target has a select instruction (x86 cmov, aarch64 csel) |
| **Install** | built into std; branchless since 1.76, fixed loop count since 1.82 |
| **Links** | [documentation](https://doc.rust-lang.org/std/primitive.slice.html#method.binary_search) · [benchmark](https://github.com/rust-lang/rust/pull/117722) |

## Verdict

In the in-tree libcore benchmarks, the Rust 1.76 change to a branchless update of the search bounds roughly halved lookup time on 1,000- and 10,000-element slices (43 to 21 ns, 64 to 34 ns) and cut it by 30% on 1,000,000 elements (132 to 92 ns). Rust 1.82 went further, making the loop count depend only on the slice length and forcing conditional moves with select_unpredictable; the release notes say it significantly improves performance, but neither its PR description nor the notes give numbers, so the measured gain is the 1.76 one.

**Why tier C:** The change's author measuring it with std's public in-tree benchmarks; the machine, OS and toolchain are not stated, and the 1.82 rewrite has no published numbers.

## Use it when

- Already the default for binary_search, binary_search_by and binary_search_by_key; no code change needed
- Lookups in sorted slices that fit in cache, where branch mispredictions rather than memory latency dominate

## Skip it when

- Very large slices with many lookups, where cache misses dominate: an Eytzinger (BFS) layout with prefetching, or a B-tree style index, addresses the memory side that this change does not

## How it is fast

A binary search over random keys mispredicts about half its comparison branches, and each miss costs a pipeline flush. Rust 1.76 replaced the if/else on the Ordering with a branchless reassignment of the bounds, which LLVM compiles to cmov. Rust 1.82 (from #128254) removed the early return on Equal so the iteration count depends only on the length, and uses select_unpredictable to stop LLVM turning the cmov back into a branch; with a constant length LLVM can unroll it to 3-4 instructions per step with no branches.

## What it costs

- The 1.82 version no longer exits early when it hits an equal element, so a lucky early match costs as much as a full search

## Problems with the evidence

- Only the 1.76 step has published numbers, and on an unnamed machine; the 1.82 rewrite is described as a significant improvement without a benchmark in its PR description
- With duplicates, the index returned changed in 1.52, 1.76 and 1.82: the docs only promise 'any one of the matches', so code that relied on the old choice can break
- An earlier change in Rust 1.52 that returned early on Equal made duplicate-heavy searches faster but the 1,000,000-element case slightly slower (about 183-185 ns to 194-200 ns)

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> Refactor the if/else checking on cmp::Ordering variants to a "branchless" reassignment of left and right.
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1             43.00ns/iter +/- 3.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1_with_dups   25.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1_worst_case  10.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2             64.00ns/iter +/- 1.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2_with_dups   42.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2_worst_case  16.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3            132.00ns/iter +/- 2.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3_with_dups  108.00ns/iter +/- 2.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3_worst_case  33.00ns/iter +/- 3.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1            21.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1_with_dups  14.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l1_worst_case  9.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2            34.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2_with_dups  23.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l2_worst_case 16.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3            92.00ns/iter +/- 3.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3_with_dups  63.00ns/iter +/- 1.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> slice::binary_search_l3_worst_case 29.00ns/iter +/- 0.00ns
>
> — [github.com/rust-lang/rust/pull/117722](https://github.com/rust-lang/rust/pull/117722)

> if cmp == Less {                 left = mid + 1;             } else if cmp == Greater {                 right = mid;             } else {
>
> — [github.com/rust-lang/rust/blob/82e1608dfa6e0b5569232559e3d385fea5a9…](https://github.com/rust-lang/rust/blob/82e1608dfa6e0b5569232559e3d385fea5a93112/library/core/src/slice/mod.rs)

> Cache::L1 => 1000,      // 8kb
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/coretests/benches/slice.rs)

> Cache::L3 => 1_000_000, // 8Mb
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/coretests/benches/slice.rs)

> // Lookup the whole range to get 50% hits and 50% misses.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/coretests/benches/slice.rs)

> The standard library has a new implementation of `binary_search` which significantly improves performance ([#128254](https://github.com/rust-lang/rust/pull/128254)). However when a sorted slice has multiple values which compare equal, the new implementation may select a different value among the equal ones than the old implementation.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> This restores the original binary search implementation from #45333 which has the nice property of having a loop count that only depends on the size of the slice.
>
> — [github.com/rust-lang/rust/pull/128254](https://github.com/rust-lang/rust/pull/128254)

> This results in a very compact code sequence of 3-4 instructions per binary search step and zero branches.
>
> — [github.com/rust-lang/rust/pull/128254](https://github.com/rust-lang/rust/pull/128254)

> base = hint::select_unpredictable(cmp == Greater, base, mid);
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/core/src/slice/mod.rs)

> The new implementation has a lot of improvement in duplicates cases, while in binary_search_l3 case, it's a little bit slower than the old one.
>
> — [github.com/rust-lang/rust/pull/74024](https://github.com/rust-lang/rust/pull/74024)

</details>
