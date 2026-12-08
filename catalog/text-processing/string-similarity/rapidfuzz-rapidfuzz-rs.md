# rapidfuzz (bit-parallel string distances)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of the RapidFuzz C++ string-metric library; its charts show Levenshtein, OSA and Jaro 5x to 16x faster than strsim 0.10 on 126-character strings.

| | |
|---|---|
| **Beats** | strsim 0.10.0 (generic_levenshtein, osa_distance, generic_jaro, generic_jaro_winkler, generic_damerau_levenshtein), before strsim 0.11's January 2024 OSA and Damerau-Levenshtein rewrites |
| **Claimed result** | Read off the SVG charts' plotted points at 126-character random alphanumeric strings, rapidfuzz vs strsim 0.10.0 per comparison: Levenshtein about 1.2 vs 11.5 µs (9x), OSA 1.5 vs 23.6 µs (16x), Jaro 0.86 vs 4.9 µs (5.7x), Jaro-Winkler 1.0 vs 5.1 µs (5x), Damerau-Levenshtein 37 vs 218 µs (5.9x), at 32 characters Levenshtein about 0.10 vs 0.76 µs (derived from page data) |
| **Workload** | One distance or similarity between two random alphanumeric strings of equal length, lengths 2 to 126 in steps of 2, for Levenshtein, OSA, Jaro, Jaro-Winkler and Damerau-Levenshtein; rapidfuzz on bytes (OSA on chars) and with its BatchComparator, strsim through its generic_* functions on bytes (osa_distance on &str). |
| **Metric** | time per comparison (criterion mean) |
| **Measured** | 2023-11-26 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target; no SIMD intrinsics, bit-parallel algorithms on 64-bit words |
| **Install** | cargo add rapidfuzz |
| **Links** | [repository](https://github.com/rapidfuzz/rapidfuzz-rs) · [documentation](https://docs.rs/rapidfuzz) · [benchmark](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/levenshtein.svg) |

## Verdict

The charts show rapidfuzz well ahead of strsim 0.10.0 once strings pass a few dozen characters, about 5x to 16x at 126 characters, but the numbers exist only as plotted points, the run is from November 2023, and strsim 0.11.0 (January 2024, by the same author) cut its Damerau-Levenshtein runtime by more than 70% and also sped up OSA, so two of the five gaps are smaller than charted. On short strings the lines sit within a pixel or two of each other.

**Why tier D:** First-party, and the results are SVG charts with no values in text; the numbers here are read off the plotted points. The criterion benchmark code is in the repository, but no CPU, OS or rustc version is given.

## Use it when

- You compare strings of dozens to hundreds of characters, where the bit-parallel algorithms pull away
- You compare one query against many candidates: BatchComparator caches the query's bitmasks
- You can set a score cutoff, which lets rapidfuzz stop early

## Skip it when

- Your strings are short (names, words under about 16 characters): the charts cannot separate the two libraries there
- Binary size matters more than speed: strsim is the smaller dependency, and its 0.11 release cut the size of its OSA and Damerau-Levenshtein code by more than 25%
- You need Damerau-Levenshtein or OSA and already use strsim 0.11, which closed part of the charted gap

## How it is fast

rapidfuzz uses bit-parallel algorithms (Hyyrö's for Levenshtein and OSA, a bit-parallel Jaro) that process up to 64 characters of one string per machine-word operation, so cost grows roughly with n*m/64 instead of n*m. It also trims common prefixes and suffixes, can exit early with a score cutoff, and the BatchComparator precomputes the pattern bitmasks of one string for repeated comparisons. strsim fills the full dynamic-programming table one cell at a time.

## What it costs

- Larger and more generic API than strsim (iterator-based, Args builders, BatchComparator) and more code in the binary
- No release since 0.5.0 in December 2023, though the repository still gets commits
- Crate metadata says MIT while the repository ships both MIT and Apache-2.0 license files

## Problems with the evidence

- Numbers exist only as SVG charts; the values above were read from the plotted points, so they are approximate (about 0.03 µs per pixel on the faster charts)
- Measured against strsim 0.10.0; strsim 0.11.0 (January 2024) reduced Damerau-Levenshtein runtime by more than 70% and improved OSA, and no rerun has been published
- No CPU, OS, rustc version or build flags given; random strings are regenerated on each run
- rapidfuzz was given bytes while most strsim users call the &str functions, which iterate chars; strsim was measured through its generic_* functions on bytes, which is a like-for-like but not the common call
- Both crates now come from the same place: strsim's repository has moved to the rapidfuzz organisation, which published the 0.11 rewrites

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Levenshtein: Comparison
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/levenshtein.svg)

> Average time (µs)
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/levenshtein.svg)

> rapidfuzz (BatchComparator)
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/levenshtein.svg)

> OSA: Comparison
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/osa.svg)

> Damerau Levenshtein: Comparison
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/damerau_levenshtein.svg)

> JaroWinkler: Comparison
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/jaro_winkler.svg)

> Jaro: Comparison
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/results/jaro.svg)

> strsim = "0.10.0"
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/Cargo.toml)

> for i in (2..128).step_by(2) {
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/benches/bench_levenshtein.rs)

> black_box(strsim::generic_levenshtein(
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/benches/bench_levenshtein.rs)

> .sample_iter(&Alphanumeric)
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/benches/bench_levenshtein.rs)

> black_box(strsim::osa_distance(val.0, val.1));
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/rapidfuzz-benches/benches/bench_osa.rs)

> If you are sure the input strings are ASCII only it's usually faster to operate on bytes
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/Readme.md)

> ## [0.11.0] - (2024-01-07)
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> - improve OSA implementation   - reduce runtime
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> reduce runtime in our own benchmark by more than `70%`
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> reduce binary size by more than `25%`
>
> — [github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e…](https://github.com/rapidfuzz/strsim-rs/blob/dacc84c0dc61eff0ee0ff66962bcf2e17018ad26/CHANGELOG.md)

> license = "MIT"
>
> — [github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba…](https://github.com/rapidfuzz/rapidfuzz-rs/blob/99d5f54cb58ffe3bd75505a48cba95dc3352cb46/Cargo.toml)

</details>
