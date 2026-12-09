# nested (flat Vec<String> / Vec<Vec<T>> replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Stores a list of strings or slices in one buffer plus an index vector; collected words 2.1x faster than Vec<String> in its README bench.

| | |
|---|---|
| **Beats** | Vec<String> built by collecting owned Strings |
| **Claimed result** | Collecting all words of src/lib.rs: Nested<String> 55,381 ns/iter vs Vec<String> 117,203 ns/iter; collecting and then counting words containing 'a': 95,127 vs 142,245 ns/iter. 2.1x and 1.5x faster (derived from page data). |
| **Workload** | Splitting the crate's own src/lib.rs on whitespace and collecting the words, optionally followed by a filter-and-count pass over them |
| **Metric** | time per iteration (ns/iter, libtest #[bench]) |
| **Toolchain** | nightly (#![feature(test)]); version not stated |
| **Last commit** | 2020-03-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add nested |
| **Links** | [repository](https://github.com/tafia/nested) · [documentation](https://docs.rs/nested) · [benchmark](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/README.md) |

## Verdict

The README's libtest bench collected the words of a source file into Nested<String> 2.1x faster than into Vec<String>, and 1.5x faster when the words are also scanned afterwards (derived from page data). The result follows from doing 2 allocations instead of one per item, but it is one small nightly benchmark from 2020 or earlier with no machine or toolchain stated.

**Why tier C:** First-party nightly libtest benchmark with the bench code in the repository, but no hardware, toolchain or date, and a single small input.

## Use it when

- You build a large list of strings or byte slices once and then only read them as &str or &[T]
- Allocation count or allocator pressure shows up in profiles of tokenizing or splitting text

## Skip it when

- Items must be mutated or removed individually, or handed out as owned Strings
- The list is small enough that allocation cost does not matter

## How it is fast

All items are appended to one contiguous data buffer and a second vector records where each item ends, so building n items costs two growing allocations instead of n + 1, and reading them back walks contiguous memory.

## What it costs

- Items are borrowed as &str or &[T]; removing from the middle means moving data
- pop and split_off allocate to return owned items

## Problems with the evidence

- One libtest benchmark on a small input, from 2020 or earlier, with no machine or toolchain stated; allocators have improved since
- The crate has had no commits since March 2020

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Instead of having n + 1 allocations, you'll only have 2.
>
> — [github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b…](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/README.md)

> Here are the benches for collecting all words in src/lib.rs file:
>
> — [github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b…](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/README.md)

> test bench_nested_string      ... bench:      55,381 ns/iter (+/- 7,852) test bench_nested_string_iter ... bench:      95,127 ns/iter (+/- 8,253) test bench_vec_string         ... bench:     117,203 ns/iter (+/- 13,089) test bench_vec_string_iter    ... bench:     142,245 ns/iter (+/- 24,701)
>
> — [github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b…](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/README.md)

> let words = src.split_whitespace().collect::<Nested<String>>();
>
> — [github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b…](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/benches/bench.rs)

> .map(|s| s.to_string())             .collect::<Vec<_>>();
>
> — [github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b…](https://github.com/tafia/nested/blob/e05b2e872c76f568ef559ff4d8d4d4897f0b6b8b/benches/bench.rs)

</details>
