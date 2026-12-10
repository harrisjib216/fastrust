# brotli (rust-brotli, pure-Rust Brotli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `BSD-3-Clause AND MIT` · 🟢 active

> Pure-Rust Brotli encoder and decoder ported from Google's C library; measured slower than C, from 72% of its decode speed (2016) to about 3x its time (2026 chart).

| | |
|---|---|
| **Beats** | Google's C Brotli library: the -O3 gcc-4.9 decompressor in Dropbox's 2016 test, Brotli C 1.1.0 in Bürli's 2026 charts |
| **Claimed result** | None: decompression 217 MB/s, 72% of the speed of the -O3 C decompressor; 224 MB/s without zeroed allocations and 249MB/s with unsafe indexing, within 82% of the C code. In Bürli's 2026 q0-q5 web-corpus geomean, rust-brotli 8.0.4 compress time is about 2.4x and decompress time about 3x Google Brotli C 1.1.0's (derived from page data: SVG bar heights). |
| **Workload** | Dropbox: decompressing 4 MB blocks of Brotli data. Bürli: compress and decompress a 14-file web corpus (224 B to 7.9 MB) at qualities 0 to 5, geometric mean of seconds per GB. |
| **Metric** | throughput |
| **Hardware** | Intel Core i7-4790 @ 3.60GHz (Dropbox); Linux VM on a 2018 Mac Mini, Intel Core i7-8700B @ 3.20GHz, turbo off (Bürli) |
| **Toolchain** | C reference built with gcc-4.9 -O3 (Dropbox); rustc not stated |
| **Measured** | 2016-06-29 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target, including no_std with a custom allocator; also exposes a C ABI |
| **Install** | cargo add brotli |
| **Links** | [repository](https://github.com/dropbox/rust-brotli) · [documentation](https://docs.rs/brotli) · [benchmark](https://dropbox.tech/infrastructure/lossless-compression-with-brotli) |

## Verdict

rust-brotli has never been measured faster than the C library. Dropbox's own 2016 numbers put its decompressor at 72% of C's speed (82% with an unsafe build), and a 2026 chart from a competing Rust codec shows rust-brotli 8.0.4 taking about 2.4x C's compress time and about 3x its decompress time at quality 0-5.

**Why tier B:** Dropbox's own 2016 numbers (CPU and C compiler named, no benchmark code) are backed by an independent 2026 run by compress-utils, which publishes machines, competitor versions, inputs and methodology for rust-brotli 9 against Google's C Brotli; compress-utils is itself a C-backed codec library, and its tables are one sample per cell.

## Use it when

- You need Brotli without a C toolchain (wasm, no_std, cross-compiling) and can accept slower coding than the C library

## Skip it when

- Brotli speed matters: bind the C library (brotlic, or brotli-sys-style bindings) instead
- You expect the pure-Rust port to beat C; no published measurement shows that

## How it is fast

It is not faster. It is a port of the C reference code that replaces raw pointers with bounds-checked slices and a pluggable allocator. Dropbox traced its 2016 gap to zeroed allocations, bounds checks in Huffman table lookups, and offsets that C keeps as cached pointers.

## What it costs

- Slower than the C library in every published comparison
- Adds multithreaded compression of a single file and concatenable streams; no speed numbers are published for either

## Problems with the evidence

- The Dropbox numbers are from 2016, decompressor only, on a 2014 CPU; no newer first-party comparison is published
- The newer comparison is from Bürli, a competing pure-Rust Brotli codec, run in a VM and published only as SVG bar charts; the ratios here are read from bar heights
- Bürli's corpus is mostly small web files, where per-call setup weighs more than in Dropbox's 4 MB blocks
- Bürli tested rust-brotli 8.0.4; the crate is now at 9.1.5, whose 9.1.0 release lists decoder speedups
- The 249 MB/s figure needed a build flag that swapped bounds-checked indexing for get_unchecked
- compress-utils, a C-backed multi-codec library whose Rust binding wraps Google's C Brotli, benchmarked rust-brotli (brotli crate 9) against that C core in October 2026 on AWS Graviton4 and Xeon 6975P-C instances, single-threaded, one sample per cell, compressing and decompressing the 10.2 MB dickens text at ratio-matched levels: rust-brotli decompressed at 0.76x to 0.97x and compressed at 0.59x to 0.98x of C's speed, never faster, even though the C side was called through FFI.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> Currently the decompressor runs at 72% of the speed of the vanilla -O3 optimized Brotli decompressor in gcc-4.9 for decompressing 4 megabyte blocks of data.
>
> — [dropbox.tech/infrastructure/lossless-compression-with-brotli](https://dropbox.tech/infrastructure/lossless-compression-with-brotli)

> This means it is able to safely decompress Brotli data at 217 MB/s on a Intel(R) Core(TM) i7-4790 CPU @ 3.60GHz.
>
> — [dropbox.tech/infrastructure/lossless-compression-with-brotli](https://dropbox.tech/infrastructure/lossless-compression-with-brotli)

> Telling the Rust allocator to avoid zeroing the memory when allocating for Brotli improves the speed to 224 MB/s.
>
> — [dropbox.tech/infrastructure/lossless-compression-with-brotli](https://dropbox.tech/infrastructure/lossless-compression-with-brotli)

> Activating unsafe mode results in another gain, bringing the total speed up to 249MB/s, bringing Brotli to within 82% of the C code.
>
> — [dropbox.tech/infrastructure/lossless-compression-with-brotli](https://dropbox.tech/infrastructure/lossless-compression-with-brotli)

> 14-file web corpus: q0..q5 pipeline geomean @100 MB/s (lower is better)
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Linux VM on a 2018 Mac Mini, Intel Core i7-8700B @ 3.20GHz, performance governor, turbo off
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Google Brotli C 1.1.0
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> rust-brotli 8.0.4
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Encodes and decodes small inputs, from 512 B, faster than rust-brotli, mbrotli, and Google's C library.
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/README.md)

> The binding calls the C core through hand-written FFI, measured against flate2 (with the pure-Rust miniz_oxide backend and with zlib-rs), the zstd and xz2 crates (which bundle C libzstd and liblzma), the pure-Rust brotli, lz4_flex and snap crates and the bzip2 crate (libbz2-rs).
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/rust.md)

> | **brotli** | **compress-utils** | **2.52** | **181** | **325** | **3.10** | **27.1** | **407** | **3.57** | **0.65** | **383** | | brotli | brotli crate | 2.52 | 127 (0.70x) | 287 (0.88x) | 3.10 | 17.6 (0.65x) | 364 (0.89x) | 3.57 | 0.64 (0.98x) | 372 (0.97x) |
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/rust.md)

> | **brotli** | **compress-utils** | **2.52** | **198** | **336** | **3.10** | **32.7** | **521** | **3.57** | **0.71** | **494** | | brotli | brotli crate | 2.52 | 121 (0.61x) | 254 (0.76x) | 3.10 | 19.4 (0.59x) | 436 (0.84x) | 3.57 | 0.70 (0.98x) | 392 (0.79x) |
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/rust.md)

> c8g is AWS c8g.xlarge (Graviton4, arm64), Linux 7.0.0-1014-aws; c8i is AWS c8i.xlarge (Intel Xeon 6975P-C, x86-64), Linux 7.0.0-1014-aws.
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/README.md)

> brotli brotli crate 9
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/README.md)

> Treat any gap under 10% as a tie
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/README.md)

> Generated by benchmarks/publish.py from run 2026-10-29, commit c3ae4b7 plus driver fixes; do not edit by hand.
>
> — [github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f609…](https://github.com/dupontcyborg/compress-utils/blob/cf73f1d345cae3aa587f6096884de4c2c2f73bb2/docs/benchmarks/rust.md)

</details>
