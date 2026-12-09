# libsais (Rust bindings to the libsais suffix array library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust bindings over C (libsais, built with cc; OpenMP optional)` · `MIT OR Apache-2.0` · 🟢 active

> Safe Rust wrapper around Ilya Grebnov's C libsais; 4.4x faster than the suffix crate single-threaded, and 13x with 8 threads, on a 2 GB genome.

| | |
|---|---|
| **Beats** | The suffix crate 1.3 (BurntSushi's SuffixTable), with divsufsort 2.0 (a Rust port), bio 3, psacak, sais-drum and sufr alongside |
| **Claimed result** | First 2 GB of the human genome, AMD Ryzen 7 PRO 8840HS laptop, elapsed seconds and peak GB: Libsais 77.042 s, 8.006233088 GB; LibsaisOpenMp (8 threads) 26.055 s; Divsufsort 176.659 s; Suffix 337.861 s, 11.259923456 GB; Bio 956.859 s, 23.92309248 GB; Psacak 256.229 s; PsacakThreads 137.238 s; SaisDrum 286.169 s. Single-threaded libsais is 4.4x faster than the suffix crate, 2.3x faster than divsufsort and 12.4x faster than bio; with 8 threads it is 13x faster than suffix (derived from page data). |
| **Workload** | Suffix array construction over the first 2 GB of the human reference genome as bytes (i32 indices where supported), one run per library, recording wall time and peak process memory; multithreaded libraries were given 8 threads |
| **Metric** | time and peak memory |
| **Hardware** | AMD Ryzen 7 PRO 8840HS (8 cores), 32 GB RAM, laptop |
| **OS** | Windows |
| **Toolchain** | Default cargo release build (rustc version not stated); libsais 0.2.0, suffix 1.3, divsufsort 2.0, bio 3 |
| **Measured** | 2025-10 |
| **Last commit** | 2025-09-21 |
| **Platforms** | Targets with a C compiler; the default openmp feature needs an OpenMP runtime |
| **Install** | cargo add libsais |
| **Links** | [repository](https://github.com/feldroop/libsais-rs) · [documentation](https://docs.rs/libsais) · [benchmark](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md) |

## Verdict

Building the suffix array of the first 2 GB of the human genome took the libsais bindings 77.0 s on one thread against 337.9 s for the suffix crate (4.4x) and 176.7 s for the divsufsort port (2.3x), and 26.1 s with 8 OpenMP threads against 137.2 s for psacak's 8-thread mode; libsais also had the lowest memory, about 8.0 GB to suffix's 11.3 GB (ratios derived from page data). It is one input on one laptop, measured by the bindings' author, and the suffix crate works on UTF-8 str, which its README calls not entirely fair.

**Why tier C:** Run by the author of the bindings (who flags the bias) with public benchmark code, the CPU and the raw results in JSON; the rustc version and build settings are not stated and each library ran once.

## Use it when

- Building suffix arrays, LCP arrays or the Burrows-Wheeler transform over large byte texts such as genomes or compression blocks
- You can use multiple cores: the 8-thread run was about 3x faster than single-threaded libsais

## Skip it when

- You need pure Rust with no C compiler: henriksson-lab's libsais-rs translation exists but its own benchmarks put it 1.18x to 1.26x slower than the C library
- Texts are longer than about 2.1 G symbols and memory is tight: 64-bit indices double the array to 16 GB for 2 GB, and the author suggests psacak for 32-bit unsigned indices
- You need a suffix table over Unicode str with search built in, which the suffix crate provides

## How it is fast

libsais implements the SA-IS induced-sorting algorithm with heavy cache tuning, including software prefetching in the induction scans, and can parallelize its phases with OpenMP. The crate adds only light safety checks around the C calls. The suffix crate also builds its table with SA-IS, but over UTF-8 str rather than bytes.

## What it costs

- Depends on a C build of libsais and, by default, an OpenMP runtime
- i32 and i64 inputs (large alphabets) carry extra checks, which the README notes as the exception to its negligible overhead

## Problems with the evidence

- One input, one machine, one run per library, measured by the author of these bindings
- The suffix crate works on str and handles UTF-8, which the benchmark README says makes the comparison not entirely fair
- The bindings' README warns the crate is not yet battle-tested

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - Input data: The first 2GB of the human genome. This makes sure that the libraries computing `i32`-based suffix arrays can participate.  - The benchmarks were executed on a Windows laptop with an AMD Ryzen 7 PRO 8840HS (octa-core) processor and 32 GB of RAM. - The libraries with multithreading support were instructed to use 8 threads.
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md)

> - [`suffix`]: A library for UTF8-encoded (`str`) texts and not byte arrays `[u8]`. This library has to deal with the complexity of UTF-8 and comparing it to the other libraries is not entirely fair.
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md)

> - [`libsais`](https://github.com/feldroop/libsais-rs): Rust bindings for the C library [`libsais`], supports multithreading optionally. (bias alert: I created the bindings)
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md)

> [`libsais`] provides the fastest implementation and is among the most memory efficient ones.
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md)

> Only for texts of length between $2^{31}$ (~2.1G) and $2^{32} -1$ (~4.2G) for which indices don't fit into an `i32`, [`psacak`] might be a more memory efficient solution.
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/README.md)

> "Bio": {     "elapsed_time_secs": 956.859,     "peak_memory_usage_gb": 23.92309248   },   "SaisDrum": {     "elapsed_time_secs": 286.169,
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "LibsaisOpenMp": {     "elapsed_time_secs": 26.055,
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "Suffix": {     "elapsed_time_secs": 337.861,     "peak_memory_usage_gb": 11.259923456   },
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "Psacak": {     "elapsed_time_secs": 256.229,
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "PsacakThreads": {     "elapsed_time_secs": 137.238,
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "Divsufsort": {     "elapsed_time_secs": 176.659,
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> "Libsais": {     "elapsed_time_secs": 77.042,     "peak_memory_usage_gb": 8.006233088   },
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

> bio = "3" divsufsort = "2.0" libsais = "0.2.0" libsufr = "0.7" psacak = "0.1" sais_drum = "0.1.1" suffix = "1.3"
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/Cargo.toml)

> This library only adds a few safety checks, which should not impact performance in a relevant way. A notable exception is the suffix array construction for `i32` and `i64` inputs.
>
> — [github.com/feldroop/libsais-rs/blob/366f814acd84424ccfd56702f2fffce…](https://github.com/feldroop/libsais-rs/blob/366f814acd84424ccfd56702f2fffce43cbd80b1/README.md)

> this crate is not yet battle-tested, there might be bugs.
>
> — [github.com/feldroop/libsais-rs/blob/366f814acd84424ccfd56702f2fffce…](https://github.com/feldroop/libsais-rs/blob/366f814acd84424ccfd56702f2fffce43cbd80b1/README.md)

> README.md                            len=    8911 iter=200  rust=   0.351 ms  c=   0.286 ms  ratio= 1.23x  rust_rss=    2560 KiB  c_rss=    2240 KiB  rss_ratio= 1.14x libsais/src/libsais.c                len=  388397 iter= 40  rust=  10.486 ms  c=   8.316 ms  ratio= 1.26x  rust_rss=    4800 KiB  c_rss=    4160 KiB  rss_ratio= 1.15x generated/mixed-1MiB                 len= 1048576 iter= 10  rust= …
>
> — [github.com/henriksson-lab/libsais-rs/blob/24aa9abf4a7dc6b984568e013…](https://github.com/henriksson-lab/libsais-rs/blob/24aa9abf4a7dc6b984568e01340fadc0e3e23a01/README.md)

> "Libsais64": {     "elapsed_time_secs": 78.471,     "peak_memory_usage_gb": 16.006171648   }
>
> — [github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596a…](https://github.com/feldroop/crates-io-saca-benchmark/blob/3924c6de0d3bc596aa399c75ab6a700a38759a15/results.json)

</details>
