# yeslogic-unicode-script (two-level table lookup of the Unicode Script property)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Unicode Script lookup via a two-level table, claimed ~5-10x faster than binary search in one unbenchmarked README sentence.

| | |
|---|---|
| **Beats** | The unicode-script crate (unicode-rs), which looks up scripts by binary search over range tables |
| **Claimed result** | '~5–10× faster than the typical binary search approach' (no published measurements) |
| **Workload** | Looking up the Unicode Script property of a char |
| **Metric** | Time per lookup (not published) |
| **Measured** | 2020-01 |
| **Last commit** | 2024-10-30 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add yeslogic-unicode-script |
| **Links** | [repository](https://github.com/yeslogic/unicode-script) · [documentation](https://docs.rs/yeslogic-unicode-script) · [benchmark](https://github.com/yeslogic/unicode-script/blob/3ffadf0720e4d285bafe68fa91cd2c042f1fe90e/README.md) |

## Verdict

The README's only figure is that 'Benchmarks showed this approach to be ~5–10× faster than the typical binary search approach'; no benchmark code, numbers, hardware or date beyond the January 2020 commit are published. A two-level table indexed by code point is O(1) against an O(log n) binary search over about 2,000 ranges, so the direction is very likely right. The binary-search baseline still applies: unicode-rs/unicode-script still uses bsearch_range_value_table. Treat the magnitude as unverified.

**Why tier D:** A single first-party sentence with no published benchmark.

## Use it when

- Script lookup sits in a hot loop, e.g. text shaping or itemisation

## Skip it when

- You need Script_Extensions, which this crate does not provide
- 43 KiB of tables matters more than lookup speed

## How it is fast

A build script turns ucd-generate's range table into a two-level array: the code point's high bits select a deduplicated block and the low bits index into it, so a lookup is two array loads instead of a binary search.

## What it costs

- About 43 KiB of tables

## Problems with the evidence

- No benchmark code or numbers published

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> This approach trades off some space for faster lookups. The tables take up about 43KiB. Benchmarks showed this approach to be ~5–10× faster than the typical binary search approach.
>
> — [github.com/yeslogic/unicode-script/blob/3ffadf0720e4d285bafe68fa91c…](https://github.com/yeslogic/unicode-script/blob/3ffadf0720e4d285bafe68fa91cd2c042f1fe90e/README.md)

> compiles this into a two level look up table. The look up time is constant as it is just indexing into two arrays.
>
> — [github.com/yeslogic/unicode-script/blob/3ffadf0720e4d285bafe68fa91c…](https://github.com/yeslogic/unicode-script/blob/3ffadf0720e4d285bafe68fa91cd2c042f1fe90e/README.md)

> pub fn bsearch_range_value_table<T: Copy>(c: char, r: &'static [(char, char, T)]) -> Option<T> {
>
> — [github.com/unicode-rs/unicode-script/blob/e4a3c2e7af8ab8c29f33f7154…](https://github.com/unicode-rs/unicode-script/blob/e4a3c2e7af8ab8c29f33f7154893608f22eeb2c7/src/tables.rs)

</details>
