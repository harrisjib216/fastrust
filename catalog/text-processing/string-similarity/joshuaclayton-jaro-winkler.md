# jaro_winkler

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Byte-based Jaro-Winkler that measured 2.3x to 5.7x faster than strsim 0.10 in 2022; it returns different scores from strsim 0.11 and the table predates both crates' rewrites.

| | |
|---|---|
| **Beats** | strsim 0.10.0 jaro_winkler on &str (char-based) |
| **Claimed result** | jaro_winkler vs strsim 0.10.0, per call: 40 vs 90 ns (9 and 10 characters, 2.3x), 19 vs 47 ns (4 and 5, 2.5x), 21 vs 106 ns (4 and 25, 5.0x), 498 vs 2815 ns (223 and 29, 5.7x), 10147 vs 25195 ns (223 and 188, 2.5x) (ratios derived from page data) |
| **Workload** | Jaro-Winkler similarity of five fixed ASCII string pairs, from 4 to 223 characters, one call per iteration. |
| **Metric** | time per call (criterion) |
| **Hardware** | Apple M1 (2021 Mac) |
| **Measured** | 2022-11-23 |
| **Last commit** | 2026-03-30 |
| **Platforms** | Any Rust target; no SIMD |
| **Install** | cargo add jaro_winkler |
| **Links** | [repository](https://github.com/joshuaclayton/jaro_winkler) · [documentation](https://docs.rs/jaro_winkler) · [benchmark](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md) |

## Verdict

The README's table has it 2.3x to 5.7x faster than strsim's jaro_winkler, but it was measured in November 2022 against strsim 0.10, and the two functions do not compute the same thing: jaro_winkler works on UTF-8 bytes while strsim works on chars, and it always applies the Winkler prefix boost, which strsim 0.11 now applies only above a Jaro similarity of 0.7. The table was not rerun after the crate's 2026 bit-parallel rewrite or against strsim 0.11, so the figures describe neither current version.

**Why tier C:** First-party criterion benchmark with the code in the repository and the machine named (M1 Mac), but no rustc version, and the inputs are five fixed string literals.

## Use it when

- You score many short ASCII strings (names, identifiers) with Jaro-Winkler and do not need scores identical to strsim's

## Skip it when

- Your strings contain non-ASCII text: it measures bytes, so a multi-byte character counts as several characters
- You need strsim 0.11's semantics (boost only above 0.7 Jaro similarity) or f64 results; it returns f32 since 0.2.1
- You already use rapidfuzz, which also has a bit-parallel Jaro-Winkler

## How it is fast

It compares raw UTF-8 bytes rather than decoding chars, tracks matched positions in a u128 bitmask (no heap allocation) when the longer string is at most 128 bytes, and since 0.2 uses bit-parallel matching over 64-bit words with per-byte position masks for longer strings. strsim decodes both strings to chars (twice, to count lengths and to compare) and keeps matched flags in a heap-allocated Vec<bool>.

## What it costs

- Only Jaro-Winkler; no plain Jaro, Levenshtein or other metrics
- Small single-author crate with little use compared with strsim

## Problems with the evidence

- Measured in November 2022 on an M1 Mac against strsim 0.10.0; the README still shows those numbers after the 2026 bit-parallel rewrite, and the benchmark now pins strsim 0.11, whose Jaro and Jaro-Winkler changed (transposition fix, 0.7 boost threshold)
- Not a like-for-like function: byte-based versus strsim's char-based comparison, and a different boost rule from strsim 0.11, so scores can differ
- Five hand-picked string pairs only; no random or real-world corpus

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> A fast implementation of [Jaro-Winkler distance] comparing two `&str` values.
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> On my 2021 M1 Mac, benchmark results compared against [strsim] and [eddie]:
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> | character lengths | jaro_winkler | strsim  | eddie   |
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> | 9, 10             | 40ns         | 90ns    | 102ns   | | 4, 5              | 19ns         | 47ns    | 82ns    | | 4, 25             | 21ns         | 106ns   | 97ns    | | 223, 29           | 498ns        | 2815ns  | 1168ns  | | 223, 188          | 10147ns      | 25195ns | 12080ns |
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> jaro_winkler = "0.1.0"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> strsim = "0.10.0"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/486f4370c279877b3293691b…](https://github.com/joshuaclayton/jaro_winkler/blob/486f4370c279877b3293691b20aa59626f7d7529/Cargo.toml)

> version = "0.2.1"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/Cargo.toml)

> strsim = "0.11"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/Cargo.toml)

> license = "MIT"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/Cargo.toml)

> pub fn jaro_winkler(left_: &str, right_: &str) -> f32 {
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/src/lib.rs)

> let left_as_bytes = left.as_bytes();
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/src/lib.rs)

> jaro + prefix_length * 0.1 * (1.0 - jaro)
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/src/lib.rs)

> /// Bit-parallel Jaro-Winkler for strings where s1_len > 128.
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/src/lib.rs)

> b.iter(|| strsim::jaro_winkler(black_box($val.0), black_box($val.1)))
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/benches/bench.rs)

> - only boost similarity in Jaro-Winkler once the Jaro similarity exceeds 0.7
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> - Fix transposition counting in Jaro and Jaro-Winkler.
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> pub fn jaro_winkler(a: &str, b: &str) -> f64 {     generic_jaro_winkler(&StringWrapper(a), &StringWrapper(b)) }
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/src/lib.rs)

> type Item = char;
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/src/lib.rs)

</details>
