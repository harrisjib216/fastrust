# afsort (American flag sort for strings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> American flag (in-place MSD radix) sort for strings and bytes; about 1.4x faster than 2017's sort_unstable on random words, slower on sorted input and most integers.

| | |
|---|---|
| **Beats** | slice::sort_unstable of late 2017 (the pdqsort port std used from Rust 1.20 until ipnsort in 1.81) |
| **Claimed result** | ns per iteration, afsort vs sort_unstable: random English words 1,588,372 vs 2,193,132 at 10k and 23,101,465 vs 31,536,516 at 100k (about 1.38x and 1.37x); lowercase-only words 1,881,300 vs 2,594,388 at 10k (about 1.38x); README: 'about 40% faster'. Slower on sorted words, 806,419 vs 589,161 at 10k (about 1.37x slower), and on 1M u64, 39,730,940 vs 32,477,660 (about 1.22x slower); 1M u16 19,442,855 vs 21,401,736 (about 1.10x faster). Ratios derived from page data. |
| **Workload** | cargo bench (#[bench]) sorting a fresh clone of 10k or 100k words from a Linux English word list (random order, lowercase-only, or presorted), and of random u8 (1k), u16, u32 and u64 (1M); each timed iteration includes the clone. |
| **Metric** | time (ns per iteration) |
| **Toolchain** | nightly rustc (version not stated), cargo bench |
| **Measured** | 2017-10 |
| **Last commit** | 2024-05-07 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add afsort (0.3.1) |
| **Links** | [repository](https://github.com/antonha/afsort) · [documentation](https://docs.rs/afsort) · [benchmark](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md) |

## Verdict

In its own 2017 benchmark afsort sorted random English words about 1.4x faster than the pdqsort-based sort_unstable, but it was slower on already sorted words, u8, u32 and u64, and only about 1.1x faster on u16. The run predates ipnsort, states no hardware or rustc version, and nobody has published afsort against a current std sort.

**Why tier C:** First-party cargo bench output pasted in the README, with the benchmark code in the repository but no hardware, OS or rustc version (a late-2017 nightly).

## Use it when

- Sorting large lists of strings or byte slices by their UTF-8 bytes, such as keys for building an fst, where random words sorted about 1.4x faster than sort_unstable in 2017.

## Skip it when

- The input is often already sorted: it was about 1.37x slower on sorted words.
- Sorting integers: it was slower than sort_unstable on u8, u32 and u64 and only 1.1x faster on u16; dedicated integer radix sorts do much better.
- You need locale-aware ordering or a stable sort.

## How it is fast

American flag sort is an in-place MSD radix sort: it counts the byte at the current position across the slice, permutes the elements into up to 256 buckets in place, and recurses into each bucket on the next byte, so strings sharing a prefix are never compared from the start again. Small inputs fall back to std's sort_unstable.

## What it costs

- Unstable: equal elements may be reordered.
- Orders by raw UTF-8 bytes only; there is no comparator, so custom types implement its DigitAt trait or go through an extractor.

## Problems with the evidence

- Measured in 2017 against the pdqsort-based sort_unstable, which ipnsort replaced in Rust 1.81; no hardware or rustc version given, and no later or independent numbers.
- Every timed iteration also clones the input vector, so allocation time is in both columns and the ratios understate the difference between the sorts themselves.
- The benchmarks use #[bench] and need nightly.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> When sorting English words, this implementation seems to be about 40% faster than `sort_unstable` from the Rust standard library.
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> It is slower for strings that are already sorted.
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> For numbers, it currently seems to be slower than the standard library.
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> You can run the benchmark tests using `cargo bench` (currently requires nightly rust), like this:
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_lower_10_000_af   ... bench:   1,881,300 ns/iter (+/- 618,858)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_lower_10_000_std  ... bench:   2,594,388 ns/iter (+/- 767,774)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_rand_100_000_af   ... bench:  23,101,465 ns/iter (+/- 12,052,025)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_rand_100_000_std  ... bench:  31,536,516 ns/iter (+/- 12,910,887)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_rand_10_000_af    ... bench:   1,588,372 ns/iter (+/- 568,509)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_rand_10_000_std   ... bench:   2,193,132 ns/iter (+/- 648,297)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_sorted_10_000_af  ... bench:     806,419 ns/iter (+/- 128,186)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_en_strings_sorted_10_000_std ... bench:     589,161 ns/iter (+/- 340,707)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_u16_1_000_000_af             ... bench:  19,442,855 ns/iter (+/- 1,642,992)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_u16_1_000_000_std            ... bench:  21,401,736 ns/iter (+/- 3,607,120)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_u64_1_000_000_af             ... bench:  39,730,940 ns/iter (+/- 6,139,556)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> test sort_u64_1_000_000_std            ... bench:  32,477,660 ns/iter (+/- 1,733,969)
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/README.md)

> b.iter(|| strings.clone().sort_unstable())
>
> — [github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068c…](https://github.com/antonha/afsort/blob/6326df84311893d418335b51f0906ce7068cbce8/benches/bench.rs)

> Both the stable and unstable sort implementations in the standard library have been updated to new algorithms, improving their runtime performance and compilation time.
>
> — [blog.rust-lang.org/2024/09/05/Rust-1.81.0/](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/)

</details>
