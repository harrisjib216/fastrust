# timsort (rust-timsort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Port of Python's TimSort; its only benchmarks, from 2015, beat std's sort only on already-sorted input, and std has since adopted run detection itself.

| | |
|---|---|
| **Beats** | std's slice::sort as of 2015 (a merge sort without run detection) |
| **Claimed result** | ns/iter, rust-timsort vs the default sort of the time: sort_sorted 13,043 vs 266,431; sort_big_sorted 18,038 vs 464,047; sort_equals 1,342 vs 15,959; sort_partially_sorted 1,488,792 vs 501,055; sort_random_large 2,010,436 vs 668,164; sort_strings 11,845,502 vs 2,299,735; sort_huge 137,064,148 vs 9,503,439. That is 20x and 26x faster on sorted input, 3.0x slower on partially sorted, 3.0x slower on large random, 5.2x slower on strings and 14x slower on the huge input (derived from page data). |
| **Workload** | The crate's 16 #[bench] cases: random, sorted, partially sorted, few-unique, all-equal, string and huge vectors of several sizes |
| **Metric** | time |
| **Toolchain** | Nightly rustc with #[bench] (2015; version not stated) |
| **Measured** | 2015-06 |
| **Last commit** | 2026-08-02 |
| **Platforms** | Any Rust target, no_std |
| **Install** | cargo add timsort |
| **Links** | [repository](https://github.com/rustpython/rust-timsort) · [documentation](https://docs.rs/timsort) · [benchmark](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md) |

## Verdict

The only published numbers are from 2015, against a std sort that has since been replaced twice (a TimSort-style run-detecting merge sort in 2016, driftsort in Rust 1.81). Even then, only fully sorted and all-equal inputs were faster (13,043 vs 266,431 ns sorted); on partially sorted data it was 3x slower (1,488,792 vs 501,055 ns), and up to 14x slower on random and large inputs.

**Why tier C:** First-party nightly #[bench] output from 2015 with bench code in the repository; no hardware, OS or rustc version.

## Use it when

- You need TimSort's exact merge behaviour, for example to match Python's sort in an interpreter (RustPython's use)

## Skip it when

- Speed is the reason: std's slice::sort already detects runs, and in 2015 this crate was slower on every input except fully sorted and all-equal ones

## How it is fast

TimSort finds existing ascending or descending runs and merges them with galloping, so already-sorted input is a single linear pass. std's stable sort has detected runs the same way since 2016 and is now driftsort.

## What it costs

- Allocates a merge buffer like other stable merge sorts

## Problems with the evidence

- 2015 numbers against a std sort that has been replaced twice since; no newer benchmark is published
- The README itself says performance has vast room for improvement

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> This is still an extreme work-in-progress, and performance has vast room for improvement.
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> `benches/bench.rs` is for rust-TimSort, `benches/bench_default.rs` is for the default MergeSort that comes with Rust.
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_sorted             ... bench:      13,043 ns/iter (+/- 540)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_sorted             ... bench:     266,431 ns/iter (+/- 7,553)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_big_sorted         ... bench:      18,038 ns/iter (+/- 251)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_big_sorted         ... bench:     464,047 ns/iter (+/- 7,236)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_equals             ... bench:       1,342 ns/iter (+/- 93)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_equals             ... bench:      15,959 ns/iter (+/- 949)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_partially_sorted   ... bench:   1,488,792 ns/iter (+/- 19,015)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_partially_sorted   ... bench:     501,055 ns/iter (+/- 7,756)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_random_large       ... bench:   2,010,436 ns/iter (+/- 92,632)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_random_large       ... bench:     668,164 ns/iter (+/- 23,727)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_strings            ... bench:  11,845,502 ns/iter (+/- 247,501)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_strings            ... bench:   2,299,735 ns/iter (+/- 58,825)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_huge               ... bench: 137,064,148 ns/iter (+/- 2,159,033)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

> test sort_huge               ... bench:   9,503,439 ns/iter (+/- 377,908)
>
> — [github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faa…](https://github.com/rustpython/rust-timsort/blob/4fcaf7f6424f20949e4c98a2faacc58ae198ad64/README.md)

</details>
