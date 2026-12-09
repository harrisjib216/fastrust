# word2vec-rs (skip-gram word2vec trainer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Word embedding training](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust with a small C file for vector arithmetic` · 🔴 abandoned

> Skip-gram word2vec trainer in Rust that, in a 2017 README table, trained about 1.6x to 2.1x faster than the original word2vec C tool and gensim with a third of word2vec's memory.

| | |
|---|---|
| **Beats** | Google's original word2vec C tool (the author's mirror of the Google Code version) and gensim 0.13.3, training skip-gram on the same corpus |
| **Claimed result** | Words per second (memory), 4 threads: word2vec 332k (616M), gensim 311k (249M), word2vec-rs 641K (197M). 8 threads: word2vec 611k (616M), gensim 539k (266M), word2vec-rs 995k (203M). That is 1.93x word2vec and 2.06x gensim at 4 threads, 1.63x and 1.85x at 8 threads (derived from page data). |
| **Workload** | Skip-gram training on a 200M english corpus with 4 and 8 threads |
| **Metric** | throughput (words/sec) and memory |
| **Toolchain** | cargo build --release --features=blas at the time (OpenBLAS through blas-sys); rustc version not stated, README says Rust 1.14 or newer is tested |
| **Measured** | 2017-03 |
| **Last commit** | 2021-08-31 |
| **Platforms** | x86-64 with AVX (build.rs compiles vec_arith.c with -mavx) |
| **Install** | git clone https://github.com/mklf/word2vec-rs && cargo build --release (not published on crates.io) |
| **Links** | [repository](https://github.com/mklf/word2vec-rs) · [benchmark](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md) |

## Verdict

The README table shows about 1.9x to 2.1x the training speed of word2vec and gensim at 4 threads and 1.6x to 1.8x at 8 threads, with a third of word2vec's memory, but the numbers are from March 2017, give no hardware or training parameters, and were measured with the OpenBLAS build that the current code no longer has.

**Why tier C:** First-party README table; the code is public but there is no hardware, no corpus name beyond its size, no word2vec hyperparameters (dimensions, window, negatives, iterations) and no rustc version.

## Use it when

- You want to study a compact multi-threaded skip-gram implementation in Rust

## Skip it when

- You need a maintained, licensed trainer: use fastText, gensim or finalfusion-utils; this repository has no license file
- You need CBOW, subword or other modes; it implements skip-gram only

## How it is fast

Like the C original it trains lock-free across threads (Hogwild-style, sharing the weight matrices through an unsafe Sync wrapper), and it pushes the inner dot-product and vector-update loops into optimized code: OpenBLAS through blas-sys when benchmarked, and since May 2017 a C file compiled with -O3 -mavx using GCC vector types.

## What it costs

- Requires a C compiler and an AVX-capable x86-64 CPU
- Lock-free shared updates race by design, as in the original word2vec

## Problems with the evidence

- Numbers date from March 2017 against gensim 0.13.3; gensim and fastText have had many releases since
- The benchmarked build used the blas feature (OpenBLAS); that feature has since been removed from Cargo.toml, yet the README still tells you to build with --features=blas, which current Cargo rejects as an unknown feature
- The AVX C kernel was added in May 2017, after the benchmark, so the current code was never benchmarked
- No hardware, corpus name or hyperparameters, so it is unknown whether all three tools trained the same model
- No license file in the repository, so it is reference-only

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> A simple benchmark on a 200M english corpus:
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> 4 threads:  |tool | words per sec| memory  | |---|---|---| |word2vec| 332k  | 616M| |gensim  |311k   | 249M| |**word2vec-rs**|641K|197M |
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> 8 threads:  |tool | words per sec| memory  | |---|---|---| |word2vec| 611k  | 616M| |gensim  |539k   | 266M| |**word2vec-rs**|995k|203M |
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> * gensim version 0.13.3
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> cargo build --release --features=blas
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> Rust version 1.14 or newer is tested.
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/README.md)

> gcc::Config::new().flag("-O3").flag("-mavx").flag("-std=c99").
>
> — [github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c15490289585…](https://github.com/mklf/word2vec-rs/blob/401ec7552509aa4214e409c1549028958575d6f8/build.rs)

> blas = ["blas-sys"]
>
> — [github.com/mklf/word2vec-rs/blob/80b035ac90fa7a75cc38d3a17e6979768d…](https://github.com/mklf/word2vec-rs/blob/80b035ac90fa7a75cc38d3a17e6979768d521957/Cargo.toml)

</details>
