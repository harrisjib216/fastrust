# smartstring (SmartString inline string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> Archived inline-string String replacement; it saves allocations, but an independent benchmark drops it from access tests for being slow.

| | |
|---|---|
| **Beats** | String for short strings |
| **Claimed result** | No speed numbers in text. Allocation events 19 vs 2017 for String, peak memory 73.8 KB vs 82.7 KB, loading 1000 records (debug build). |
| **Workload** | Deserializing 1,000 JSON city records (allocation counts); string-rosetta-rs create, clone, access and compare benchmarks (charts). |
| **Metric** | memory (allocation count); time (charts only) |
| **Toolchain** | debug build for the allocation counts (smartstring 0.2.2, 2020); string-rosetta-rs run of 2026-03-09 for the access result |
| **Measured** | 2026-03-09 |
| **Adoption** | 543 stars |
| **Last commit** | 2022-03-24 |
| **Platforms** | All Rust targets (23-byte inline limit on 64-bit) |
| **Install** | cargo add smartstring |
| **Links** | [repository](https://github.com/bodil/smartstring) · [documentation](https://docs.rs/smartstring) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs) |

## Verdict

The allocation savings are real (19 allocation events against 2,017 for String in an independent 2020 test), but the README's claim that inlining makes strings faster overall is contradicted by the current independent string benchmark, which leaves smartstring out of its access test because it is too slow. The repository is archived.

**Why tier B:** Two third-party sources: string-rosetta-rs, whose access result is a remark next to charts, and the cold-string README's text tables (2026, Ryzen 9 5900X, smartstring 1.0.1), which give the memory saving and the slower access in numbers; cold-string is a competing crate. The allocation counts come from a 2020 debug build.

## Use it when

- Existing code already depends on it and allocation count, not access speed, is the measured cost.

## Skip it when

- New code: compact_str offers the same inline-string idea, is maintained, and was not singled out as slow.
- Hot paths that read string contents often: string-rosetta-rs found access too slow to chart.

## How it is fast

SmartString stores strings up to 23 bytes inside the 24 bytes a String occupies, using pointer alignment to tell inline and heap layouts apart, so short strings need no allocation. Longer strings are a regular String, and converting between the two reuses the buffer.

## What it costs

- Every access must check which layout is in use, which adds a branch over String.
- Archived repository: no fixes or updates.

## Problems with the evidence

- The access result is a remark next to a chart, with no published numbers.
- Allocation counts come from a 2020 article run in a debug build with smartstring 0.2.2; the current release is 1.0.1 (2022).
- The GitHub README was replaced in November 2026 by a pointer to Codeberg; the claim is quoted from the last GitHub version.
- Independent but from a competitor: the cold-string README (cold-string 0.5.0, October 2026, Ryzen 9 5900X) benchmarks smartstring 1.0.1 against String and other inline-string crates; smartstring's len takes 1.29 ns vs 0.43 ns for String and as_str 2.43 vs 0.69 ns on short strings (1.33 ns at 32 bytes), new is faster for inline strings (15.60 vs 29.64 ns at 0 to 4 bytes) but slower once they spill to the heap (160.37 vs 30.34 ns at exactly 32 bytes), and a Vec of short strings uses 24.0 vs 35.8 resident bytes per string (65.4 vs 70.5 at 0 to 64 bytes).

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> making strings go faster overall.
>
> — [github.com/bodil/smartstring/blob/e407ca23c747257a812d2d2e70bf33641…](https://github.com/bodil/smartstring/blob/e407ca23c747257a812d2d2e70bf336412718c3a/README.md)

> *(`smartstring` is skipped due to how slow it is)*
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/master/README.md](https://github.com/rosetta-rs/string-rosetta-rs/blob/master/README.md)

> down to 19 allocation events, and peak memory usage of 73.8 KB.
>
> — [fasterthanli.me/articles/small-strings-in-rust](https://fasterthanli.me/articles/small-strings-in-rust)

> alloc events | 2017
>
> — [fasterthanli.me/articles/small-strings-in-rust](https://fasterthanli.me/articles/small-strings-in-rust)

> peak bytes | 82.7 KB
>
> — [fasterthanli.me/articles/small-strings-in-rust](https://fasterthanli.me/articles/small-strings-in-rust)

> Read 1000 records
>
> — [fasterthanli.me/articles/small-strings-in-rust](https://fasterthanli.me/articles/small-strings-in-rust)

> This crate now lives on [Codeberg](https://codeberg.org/bodil/smartstring).
>
> — [github.com/bodil/smartstring/blob/77e74dae08c78fc6cd19f00e26b38c948…](https://github.com/bodil/smartstring/blob/77e74dae08c78fc6cd19f00e26b38c948f6724c9/README.md)

> Benchmarks were measured using an AMD Ryzen 9 5900X 12-Core Processor (3.70 GHz).
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> Resident set size in bytes per insertion of various collections. Insertions are strings with random length 0..=N:
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> smartstring       |    24.0 |    24.0 |    24.0 |    40.4 |    65.4
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> std               |    35.8 |    37.4 |    45.8 |    54.2 |    70.5
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `String`                         | 0.69      | 0.69      | 0.69       | 0.69       | 0.69        | 0.69      | 0.69      | 0.69        | 0.69        | 0.69          |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `smartstring::alias::String`     | 2.43      | 2.43      | 2.43       | 2.32       | 1.49        | 2.43      | 2.43      | 2.43        | 1.33        | 1.34          |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `String`                         | 0.43  | 0.43  | 0.43   | 0.43    |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `smartstring::alias::String`     | 1.29  | 1.28  | 1.30   | 1.29    |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `String`                         | 29.64     | 31.99     | 35.71      | 33.84      | 41.24       | 28.58     | 28.80     | 29.55       | 30.34       | 33.59         |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> | `smartstring::alias::String`     | 15.60     | 15.82     | 15.66      | 31.46      | 88.72       | 15.67     | 15.65     | 10.89       | 160.37      | 72.01         |
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> smartstring = "1.0.1"
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/bench/Cargo.toml)

</details>
