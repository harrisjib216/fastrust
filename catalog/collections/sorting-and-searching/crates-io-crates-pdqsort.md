# pdqsort (pattern-defeating quicksort crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🔴 abandoned

> Rust port of pdqsort that beat std's 2017 stable sort by about 1.8x; it became std's sort_unstable in Rust 1.20, since replaced by the faster ipnsort.

| | |
|---|---|
| **Beats** | slice::sort as of early 2017 (std's TimSort-style stable merge sort; std had no unstable sort until Rust 1.20) |
| **Claimed result** | 10 million random u64: 370 ms vs 668 ms for slice::sort (about 1.8x; ratio derived from page data); 'approximately 45% faster' on random integer arrays. In the same table rdxsort took 602 ms and quickersort 777 ms. |
| **Workload** | Sorting 10 million random u64 values (README table); the prose claim covers random integer arrays in general. |
| **Metric** | time |
| **Measured** | 2017 |
| **Platforms** | All Rust targets; no_std |
| **Install** | cargo add pdqsort (1.0.3, March 2017); on Rust 1.20 or later use slice::sort_unstable instead |
| **Links** | [documentation](https://docs.rs/pdqsort) · [benchmark](https://docs.rs/crate/pdqsort/1.0.3) |

## Verdict

The crate's lead was over std's stable sort in early 2017. The same algorithm then went into std as slice::sort_unstable, stable since Rust 1.20, and Rust 1.81 replaced that port with ipnsort, which is faster still on nearly every measured pattern. The crate has had no release since March 2017 and offers nothing sort_unstable doesn't.

**Why tier C:** First-party README table with no hardware, toolchain, date or benchmark code. The repository is no longer public; the README of the last release survives on docs.rs.

## Use it when

- Never on Rust 1.20 or later; slice::sort_unstable is the same algorithm's successor.

## Skip it when

- On Rust 1.20 or later: slice::sort_unstable was this algorithm from 1.20 and has been the faster ipnsort since 1.81.
- You need a stable sort: it may reorder equal elements.

## How it is fast

Pattern-defeating quicksort is an introsort: quicksort with careful pivot choice, insertion sort for short slices and a heapsort fallback when pivots keep going bad, plus shortcuts that finish already sorted slices in linear time and filter out elements equal to an earlier pivot. As an unstable sort it works in place, without the merge sort's buffer.

## What it costs

- Unstable: equal elements may be reordered.

## Problems with the evidence

- The only numbers are one README table without hardware, toolchain or benchmark code, measured against std's 2017 stable merge sort rather than any unstable sort.
- The GitHub repository is gone; the README survives on docs.rs and crates.io.
- No release since 1.0.3 in March 2017.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> This sort is significantly faster than the standard sort in Rust. In particular, it sorts random arrays of integers approximately 45% faster.
>
> — [docs.rs/crate/pdqsort/1.0.3](https://docs.rs/crate/pdqsort/1.0.3)

> Sorting 10 million random numbers of type u64: Sort Time pdqsort 370 ms slice::sort 668 ms quickersort 777 ms rdxsort 602 ms
>
> — [docs.rs/crate/pdqsort/1.0.3](https://docs.rs/crate/pdqsort/1.0.3)

> If you're using nightly Rust, you don't need this crate. The sort is as of recently implemented in libcore.
>
> — [docs.rs/crate/pdqsort/1.0.3](https://docs.rs/crate/pdqsort/1.0.3)

> We've added a new trio of sorting functions to the standard library:
>
> — [blog.rust-lang.org/2017/08/31/Rust-1.20/](https://blog.rust-lang.org/2017/08/31/Rust-1.20/)

> As you might imagine, fewer constraints often means faster results.
>
> — [blog.rust-lang.org/2017/08/31/Rust-1.20/](https://blog.rust-lang.org/2017/08/31/Rust-1.20/)

> The starting point for ipnsort was the source code of `slice::sort_unstable`, which itself is mostly a port of [pdqsort](https://github.com/orlp/pdqsort) by Orson Peters.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/ipnsort_introduction/text.md)

> the new partition implementation contributes a ~1.2x overall improvement for `u64` on Zen 3. While the small-sort is ~2-3x times faster.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/ipnsort_introduction/text.md)

> Both the stable and unstable sort implementations in the standard library have been updated to new algorithms, improving their runtime performance and compilation time.
>
> — [blog.rust-lang.org/2024/09/05/Rust-1.81.0/](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/)

</details>
