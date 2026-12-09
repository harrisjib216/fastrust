# introsort (dual-pivot introsort crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> Dual-pivot introsort from late 2014 that beat std's then merge sort, slightly on random data and many times over on sorted or low-cardinality data; std's sort_unstable (Rust 1.20) made it obsolete.

| | |
|---|---|
| **Beats** | std::slice::sort as of November 2014 (an allocating stable merge sort; std had no unstable sort until Rust 1.20) |
| **Claimed result** | perf.txt, elements per microsecond against std::slice::sort: geometric mean 106.7 for introsort vs 36.7 for std; 1000000 random elements 15.7 vs 14.6 (1.08); 1000000 already-sorted sawtooth elements 655.3 vs 28.2 (23.26). README: 'only 5-10% faster' on large random arrays, '~4-5 times faster' on sorted data and 'more than 20 times faster' with few unique values |
| **Workload** | Sorting i32 vectors of 10 to 1,000,000 elements in five patterns (sawtooth, random, stagger, plateau, shuffle) and six variants (as generated, reversed, half reversed, sorted, dithered) |
| **Metric** | throughput (elements per microsecond) |
| **Measured** | 2014-11 |
| **Last commit** | 2017-04-05 |
| **Platforms** | All Rust targets; no_std without the default float feature |
| **Install** | cargo add introsort (0.6.0, January 2016); on Rust 1.20 or later use slice::sort_unstable instead |
| **Links** | [repository](https://github.com/veddan/rust-introsort) · [documentation](https://docs.rs/introsort) · [benchmark](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/perf.txt) |

## Verdict

The lead was over std's 2014 merge sort: about 1.05-1.1x on large random input and 6-23x on input that is already sorted or has few distinct values. Rust 1.20 added slice::sort_unstable (pdqsort), which has the same pattern shortcuts, and Rust 1.81 replaced it with the faster ipnsort. The crate's last release was in January 2016 and its README now points to a fork, quickersort, that has itself been deprecated in favour of sort_unstable.

**Why tier C:** First-party throughput table (perf.txt) produced by code in the repository, with no hardware, compiler version or flags; measured against a std sort that no longer exists.

## Skip it when

- On Rust 1.20 or later: slice::sort_unstable covers the same cases and has been the faster ipnsort since Rust 1.81.
- You need a stable sort: introsort may reorder equal elements.

## How it is fast

A dual-pivot quicksort that sorts in place without allocating, switches to a single-pivot partition tuned for many equal elements, finishes short runs with insertion sort and falls back to heapsort when recursion gets too deep. The 2014 std sort was a stable merge sort that allocated a buffer and had no shortcut for sorted runs.

## What it costs

- Unstable: equal elements may be reordered.
- Before the float feature was made optional, sort_floats pulled in std.

## Problems with the evidence

- perf.txt dates from November 2014, before Rust 1.0; no hardware, compiler version or flags are recorded.
- The baseline is a std sort that was replaced twice: by a TimSort-style merge sort in Rust 1.15 and by driftsort in Rust 1.81, with sort_unstable added in Rust 1.20.
- The README's own pointer goes to notriddle/quickersort, which now tells users to use sort_unstable.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> # Taking the geometric mean for introsort we get 106.7, compared to 36.7 for std.
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/perf.txt)

> 1000000  1        rand      ident          15.7       14.6   1.08
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/perf.txt)

> 1000000  1        sawtooth  sort           655.3      28.2   23.26
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/perf.txt)

> On large, completely random arrays, `introsort` is only 5-10% faster than the standard sort.
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/README.md)

> For sorted data, `introsort` is ~4-5 times faster, and for data with few unique values it can be more than 20 times faster.
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/README.md)

> A more actively maintained version of this project, with several improvements, can be found at https://github.com/notriddle/quickersort.
>
> — [github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1…](https://github.com/veddan/rust-introsort/blob/f9d5f30b80c7a855425e7d44ec9c1daea9560454/README.md)

> We've added a new trio of sorting functions to the standard library:
>
> — [blog.rust-lang.org/2017/08/31/Rust-1.20/](https://blog.rust-lang.org/2017/08/31/Rust-1.20/)

> As you might imagine, fewer constraints often means faster results.
>
> — [blog.rust-lang.org/2017/08/31/Rust-1.20/](https://blog.rust-lang.org/2017/08/31/Rust-1.20/)

> The starting point for ipnsort was the source code of `slice::sort_unstable`, which itself is mostly a port of [pdqsort](https://github.com/orlp/pdqsort) by Orson Peters.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/ipnsort_introduction/text.md)

> Both the stable and unstable sort implementations in the standard library have been updated to new algorithms, improving their runtime performance and compilation time.
>
> — [blog.rust-lang.org/2024/09/05/Rust-1.81.0/](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/)

</details>
