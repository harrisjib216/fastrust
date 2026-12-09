# fcsd (front-coded string dictionary)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Succinct data structures (rank/select, wavelet trees)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Front-coded, bucketed string dictionary with ID-to-key decoding; builds about 10x faster than an fst Map and iterates faster at similar size, but looks keys up 1.5-2x slower.

| | |
|---|---|
| **Beats** | fst 0.4.7 (BurntSushi's finite-state-transducer Map, the usual compact static string set in Rust); yada 0.7.0 double-array trie also measured |
| **Claimed result** | words-100000: fcsd-8 923,720 bytes vs fst 1,073,892; build 2.37 ms vs 25.12 ms; hit 221.84 ns vs 145.46 ns; iterate 31.15 ns vs 85.65 ns per key. wiki-urls-100000: fcsd-8 1,785,613 bytes vs fst 1,534,172 (fcsd-32 1,442,134); build 4.17 ms vs 47.95 ms; hit 544.44 ns vs 256.31 ns. About 10.6x and 11.5x faster build and 1.5x and 2.1x slower hits (ratios derived from page data) |
| **Workload** | Sorted, deduplicated keys from fst's datasets (100,001 English words, 97,054 Wikipedia URLs); build and drop one dictionary, then shuffled hit/miss lookups, decode by ID and full iteration |
| **Metric** | Dictionary size in bytes; Criterion mean time per build (ms) and per key or query (ns) |
| **Hardware** | Apple M5 |
| **OS** | macOS 27.0.1 (arm64) |
| **Toolchain** | rustc 1.99.0 (b940084d7 2026-09-28), release profile, default features |
| **Measured** | 2026-10-25 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Any Rust target; no_std with an allocator when default features are off |
| **Install** | cargo add fcsd |
| **Links** | [repository](https://github.com/kampersanda/fcsd) · [documentation](https://docs.rs/fcsd) · [benchmark](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md) |

## Verdict

On the author's October 2026 run, fcsd builds about 10x faster than fst (2.37 ms vs 25.12 ms for 100,001 words) and iterates about 2.8x faster per key, at similar size (923,720 vs 1,073,892 bytes for words; on URLs the default bucket of 8 is larger than fst, 1,785,613 vs 1,534,172 bytes). But membership lookups, the operation most users of a string set care about, are 1.5-2.1x slower than fst (221.84 vs 145.46 ns per hit on words, 544.44 vs 256.31 ns on URLs), and yada is far faster again. The 'fast queries' claim holds for build, iterate and decode-by-id, not for lookup.

**Why tier A:** Benchmark crate and generated results in the repository, with the dataset (fst's own word and URL lists), CPU, OS, rustc version, Criterion settings and dependency versions stated; run by the fcsd author.

## Use it when

- You need a static sorted string set that maps keys to dense IDs and back (decode by ID), which fst does not offer
- Build time or sequential iteration dominates, such as dictionaries rebuilt often or scanned in order
- You want to query a serialized set straight from a memory-mapped file

## Skip it when

- Lookup latency matters most: fst is 1.5-2x faster per query and yada several times faster
- You need prefix/fuzzy/regex automaton queries, which fst supports and fcsd does not
- Keys are long and share little prefix with their neighbours, where the default bucket size compresses worse than fst

## How it is fast

Keys are sorted and stored in buckets where each key is written as the length of the prefix it shares with the previous key plus the remaining suffix (front coding). Construction is one sequential pass with no automaton minimisation, and iteration or decoding by ID only replays a bucket; lookups binary-search bucket headers and then decode within one bucket.

## What it costs

- Static: the set must be rebuilt to add or remove keys
- Larger buckets shrink the dictionary but slow lookups and decoding (fcsd-32 hits at 659.40 ns on URLs)

## Problems with the evidence

- Single run on one Apple M5 machine by the fcsd author; the results file says it is a local reference, not a cross-machine guarantee
- fcsd decode and iteration allocate returned keys while fst iteration borrows them, and fst is measured as a Map with u64 values, not a Set
- The crate was published in September 2021; these numbers come from the October 2026 benchmark rewrite, not the original release

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Simple and fast compression/decompression.
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/README.md)

> Measured on 2026-10-25. CPU: Apple M5; OS: macOS-27.0.1-arm64-arm-64bit-Mach-O.
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> Compiler: `rustc 1.99.0 (b940084d7 2026-09-28)`. Release profile, default features.
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> ├── fst v0.4.7
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> └── yada v0.7.0
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> ## words-100000
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> | fcsd-8 | 923,720 | 9.237 | 0.766 | 2.37 | 221.84 | 227.03 | 76.20 | 31.15 |
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> | fst | 1,073,892 | 10.739 | 0.891 | 25.12 | 145.46 | 152.45 | N/A | 85.65 |
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> ## wiki-urls-100000
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> | fcsd-8 | 1,785,613 | 18.398 | 0.377 | 4.17 | 544.44 | 551.42 | 95.25 | 37.53 |
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> | fcsd-32 | 1,442,134 | 14.859 | 0.304 | 4.09 | 659.40 | 663.17 | 235.74 | 35.84 |
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> | fst | 1,534,172 | 15.807 | 0.324 | 47.95 | 256.31 | 253.76 | N/A | 130.98 |
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/RESULTS.md)

> All implementations map keys to lexicographic IDs. fst uses `Map` with `u64` values, rather than `Set`; yada uses `u32` values.
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/README.md)

> fcsd decoding and iteration allocate returned keys; fst iteration borrows keys.
>
> — [github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4c…](https://github.com/kampersanda/fcsd/blob/b25b2ed0351de82f4b586c357006d97c4cc5b794/bench/README.md)

</details>
