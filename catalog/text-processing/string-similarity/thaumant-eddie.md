# eddie (edit distance and Jaro metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Edit-distance crate that beat strsim 0.9 by 1.2x to 12x in 2019; strsim has since rewritten its slowest metric and eddie has not been touched since 2020.

| | |
|---|---|
| **Beats** | strsim 0.9 (levenshtein, damerau_levenshtein, jaro, jaro_winkler on &str) |
| **Claimed result** | Per comparison, eddie (typo pair to unrelated pair) vs strsim 0.9: Levenshtein 60-130 vs 210 ns at 6 characters and 180-610 vs 760 ns at 15 (1.2x to 4.2x); Damerau-Levenshtein 310-740 vs 2000 ns at 6 and 620-3900 vs 7300 ns at 15 (1.9x to 11.8x); Jaro 90 vs 170 ns at 6 (1.9x); Jaro-Winkler 100 vs 220 ns at 6 (2.2x) (ratios derived from page data). README: 'at least 1.5-2x speedup for any given algorithm except Hamming'. Third-party run in the jaro_winkler crate's README, Jaro-Winkler strsim 0.10 vs eddie: 90 vs 102 ns (9 and 10 characters), 47 vs 82 ns (4 and 5) |
| **Workload** | Random words of 3 to 15 characters compared with a copy carrying two random typos, and with an unrelated word of the same length (worst case for eddie); strsim gets the same pairs. Word generation is inside the timed loop for both. |
| **Metric** | time per comparison (criterion, rounded to 2 significant digits) |
| **Hardware** | Intel Core i5-4278U 2.6 GHz |
| **Measured** | 2019-12-12 |
| **Last commit** | 2020-01-19 |
| **Platforms** | Any Rust target; no SIMD |
| **Install** | cargo add eddie |
| **Links** | [repository](https://github.com/thaumant/eddie) · [documentation](https://docs.rs/eddie) · [benchmark](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md) |

## Verdict

Eddie's December 2019 tables do show it ahead of strsim 0.9, often by the claimed 1.5x to 2x and by 1.9x to 11.8x for Damerau-Levenshtein, but the project has not re-measured since; a 2025 third-party run put its Levenshtein only 1.16x to 1.38x ahead of strsim 0.11.1. strsim 0.11 (January 2024) cut its Damerau-Levenshtein runtime by more than 70% and sped up OSA, which removes most of eddie's largest lead, and eddie itself has had no release or commit since January 2020. A 2022 third-party run against strsim 0.10 had eddie's Jaro-Winkler slower than strsim on short words, though that run built a new eddie matcher on every call.

**Why tier C:** First-party criterion benchmarks with the code in the repository and the CPU stated, but no rustc version, results rounded to two significant digits, and seven years old.

## Use it when

- You still run strsim 0.9 or 0.10 and compute Levenshtein on short words in a hot loop, reusing one eddie struct across calls

## Skip it when

- You are on strsim 0.11 or later, whose Damerau-Levenshtein and OSA rewrites postdate every eddie number
- You compare longer strings or want the fastest metrics today: rapidfuzz's bit-parallel algorithms are the maintained option
- You need a maintained dependency: no commit since January 2020

## How it is fast

Each metric is a reusable struct that keeps its char buffers and DP rows between calls instead of allocating per comparison, strips the common prefix and suffix before running the dynamic program, which is why similar words (the typo pairs) are much cheaper than unrelated ones, and runs Levenshtein over a single reused row. The eddie::slice variants skip UTF-8 decoding entirely.

## What it costs

- Metric objects hold RefCell buffers, so a single instance is not Sync and must be kept per thread
- Abandoned since 2020; strsim is maintained by the rapidfuzz organisation

## Problems with the evidence

- Benchmarks from December 2019 against strsim 0.9 on a 2014 laptop CPU; no rustc version
- Eddie's numbers are ranges because it is faster on similar words than on unrelated ones; the low end is the easy case
- Random word generation runs inside the timed loop for both libraries, which adds the same constant to each and understates the ratios
- The third-party jaro_winkler benchmark constructs a new eddie::JaroWinkler (and its buffers) on every call, which penalises eddie, so its contradicting Jaro-Winkler result is weak evidence
- An independent 2025 run in the README of the competing generic_levenshtein crate (0.2.1, AMD Ryzen 7 9700X) timed eddie 0.4.2's Levenshtein against strsim 0.11.1 on 62- and 72-character alphanumeric strings: 1,650 vs 2,279 ns for two strings of the same length and 2,531 vs 2,928 ns for different lengths, so eddie was still the fastest crate there but only 1.38x and 1.16x ahead of current strsim, below the claimed 1.5-2x (ratios derived from page data); identical strings took 61 vs 2,450 ns because eddie returns early.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> At the moment Eddie has the fastest implementations among the alternatives from crates.io that have Unicode support.
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/README.md)

> For example, when comparing common english words you can expect at least 1.5-2x speedup for any given algorithm except Hamming.
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/README.md)

> Produced on Intel Core i5-4278U 2,6 GHz. All measurements are in nanoseconds and rounded to 2 significant digits.
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> 1. Comparing the original world to it's version, modified by two random typos. 2. Comparing two unrelated words of the same length (worst case).
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> | **eddie 0.3**         | 30 - 50 | 60 - 130 | 90 - 260 | 120 - 410 | 180 - 610 | | **strsim 0.9**        |     130 |      210 |      350 |       550 |       760 |
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> | **eddie 0.3**     | 220 - 320 |   310 - 740 | 370 - 1400 | 500 - 2400 | 620 - 3900 | | **strsim 0.9**    |       940 |        2000 |       3700 |       5100 |       7300 |
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> | **eddie 0.3**  |    60 |    90 | 110 - 130 | 140 - 190 | 170 - 230 | | **strsim 0.9** |   130 |   170 |       230 |       330 |       410 |
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> | **eddie 0.3**   |    70 |   100 | 110 - 130 | 140 - 190 | 170 - 230 | | **strsim 0.9**  |   150 |   220 |       240 |       340 |       360 |
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benchmarks.md)

> strsim = "0.9"
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/Cargo.toml)

> let (s1, s2) = &gen.next();                     strsim::levenshtein(s1, s2)
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/benches/leven.rs)

> license = "MIT"
>
> — [github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198…](https://github.com/thaumant/eddie/blob/32b949dc7b6a28c9fca9bfa3e3a208441198cb1c/Cargo.toml)

> ## [0.11.0] - (2024-01-07)
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> reduce runtime in our own benchmark by more than `70%`
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> - improve OSA implementation   - reduce runtime
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> | 9, 10             | 40ns         | 90ns    | 102ns   | | 4, 5              | 19ns         | 47ns    | 82ns    | | 4, 25             | 21ns         | 106ns   | 97ns    |
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/README.md)

> strsim = "0.10.0"
>
> — [github.com/joshuaclayton/jaro_winkler/blob/486f4370c279877b3293691b…](https://github.com/joshuaclayton/jaro_winkler/blob/486f4370c279877b3293691b20aa59626f7d7529/Cargo.toml)

> b.iter(|| eddie::JaroWinkler::new().similarity(black_box($val.0), black_box($val.1)))
>
> — [github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a…](https://github.com/joshuaclayton/jaro_winkler/blob/28f3e6cb4505cad173a5f09a6bc72e6a20d3954b/benches/bench.rs)

> strsim v0.11.1 2_450 2_279 2_928
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> eddie v0.4.2 61 1_650 2_531
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> All times in ns on an AMD Ryzen 7 9700X @ 3.8GHz.
>
> — [static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.…](https://static.crates.io/readmes/generic_levenshtein/generic_levenshtein-0.2.1.html)

> const STRING1: &str = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
>
> — [docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs](https://docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs)

> make_bench! {@make_one same_length_strings STRING1 STRING2
>
> — [docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs](https://docs.rs/crate/generic_levenshtein/0.2.1/source/benches/benches.rs)

</details>
