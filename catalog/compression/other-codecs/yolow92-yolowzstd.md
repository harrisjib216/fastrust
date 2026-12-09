# yolowzstd (pure-Rust Zstandard codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust zstd codec; beats C libzstd's zstdmt about 3x on multi-core level 3/9 encode by framing independently, but libzstd stays faster on one core.

| | |
|---|---|
| **Beats** | C libzstd 1.5.7 through the zstd crate 0.14.4 (zstdmt for multi-core), plus the pure-Rust ruzstd, structured-zstd and zstd-pure-rs crates |
| **Claimed result** | Silesia, i7-10700. Multi-core encode, yolowzstd vs C libzstd zstdmt (peak of 8t/16t): L1 2,033.7 vs 1,754.2 MB/s, L3 1,069.1 vs 393.9 MB/s, L9 267.4 vs 88.4 MB/s, at ratios 3.10x vs 3.20x (L3) and 3.38x vs 3.58x (L9). Parallel multi-frame decode 5,482.9 to 6,779.2 MB/s vs libzstd single-threaded 1,099.6 to 1,271.5 MB/s. Single core: decode L3 1,110.7 vs 1,356.0 MB/s, encode L1 312.1 vs 479.9 MB/s, encode L9 52.6 vs 63.7 MB/s. 64 B payloads: decode 18,354.8 vs 2,369.9 MB/s, L3 encode 242.0 vs 64.2 MB/s. The 0.1.3 release post: level 9 encode 17.1 to 40.6 MB/s (2.37x) against its own previous version, and level 19 multi-core '11x faster than C libzstd's zstdmt' |
| **Workload** | Silesia corpus (211.9 MB, 12 files) compressed and decompressed at levels 1, 3, 9 and 19, whole-machine multi-core and single-core pinned with taskset; short payloads are prefixes of dickens from 64 B to 64 KiB |
| **Metric** | throughput (MB/s) and compression ratio |
| **Hardware** | Intel Core i7-10700 @ 2.90 GHz, 8 cores / 16 threads, 15 GiB RAM |
| **OS** | Ubuntu Linux (kernel 7.0) |
| **Toolchain** | rustc 1.99.0, release profile with lto = "fat" and codegen-units = 1 |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-06 |
| **Platforms** | x86-64 (SSE2 baseline, AVX2/BMI2 detected at run time) and AArch64 NEON, with scalar fallbacks |
| **Install** | cargo add yolowzstd |
| **Links** | [repository](https://github.com/YOLOW92/yolowzstd) · [documentation](https://docs.rs/yolowzstd) · [benchmark](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md) |

## Verdict

Multi-core encode beats libzstd's zstdmt by 1.2x at level 1 and about 2.7-3x at levels 3 and 9, and parallel multi-frame decode is 5-5.7x libzstd's single-threaded decode, but both come from splitting input into independent frames at a lower ratio. On one core libzstd is still faster everywhere except 64-byte payloads: 312 vs 480 MB/s at level 1 encode and 82-88% of its decode speed. The dev.to headline (2.37x at level 9) is against yolowzstd's own previous release.

**Why tier A:** First-party, but the comparison harness (benchmarks/compare) and archived outputs are in the repository, and the CPU, OS, rustc 1.99.0 and release profile (fat LTO, one codegen unit) are stated.

## Use it when

- You compress large buffers on many cores and can accept a slightly lower ratio for 2.7-3x the throughput of zstdmt
- You need zstd without a C toolchain, or many tiny (64 B) messages where its zero-setup path is several times faster

## Skip it when

- Single-threaded encode or decode of long streams, where libzstd and the zstd crate are faster
- You need dictionary-compressed frames, which return Error::Unsupported
- Other zstd decoders must read the stream in parallel: the multi-frame speed-up only applies to yolowzstd's own frame layout

## How it is fast

Multi-core mode cuts input into independent concatenated frames handled by a persistent thread pool, so frames also decode in parallel; within a frame it uses SIMD row-hash matchers for mid levels, a binary-tree optimal parser for high levels, entropy-based skipping of incompressible data at fast levels, BMI2 inline-assembly Huffman decoders, and tables that need no per-call clearing for tiny payloads.

## What it costs

- Independent frames cost ratio: 3.10x vs 3.20x at level 3 and 3.38x vs 3.58x at level 9
- Hand-written SIMD and inline assembly paths mean unsafe code in hot loops, despite the pure-Rust supply chain

## Problems with the evidence

- The multi-core decode figures compare yolowzstd's parallel multi-frame decode against libzstd decoding the same stream on one thread
- Tables 1 and 3 were measured on v0.3.0 and table 2 on v0.3.1
- The 2.37x and 11x numbers in the dev.to post belong to version 0.1.3 and were replaced by the README's later tables
- The crate went from 0.1.3 to 0.3.1 in two weeks; it is young and largely one author's work

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Measured on **Intel Core i7-10700 @ 2.90 GHz** (8 cores / 16 threads, 15 GiB RAM, Ubuntu Linux 7.0, `rustc 1.99.0`, `lto = "fat"`, `codegen-units = 1`), compared against C `libzstd` `1.5.7` (`zstd` crate `0.14.4` with `zstdmt`), Rust wrappers/ports, and pure-Rust Zstd crates.
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **L1** | **1,954.6 MB/s** | 1,703.1 / **2,033.7 MB/s** | 2.87x | 1,754.2 / 1,425.1 MB/s | **2.89x** | **6,440.9 / 6,529.8 MB/s** | 1,271.5 MB/s | | **L3** | **960.3 MB/s** | **1,069.1** / 714.2 MB/s | 3.10x | 393.9 / 392.7 MB/s | **3.20x** | **5,482.9 / 5,394.7 MB/s** | 1,099.6 MB/s | | **L9** | **263.1 MB/s** | 259.2 / **267.4 MB/s** | 3.38x | 88.4 / 88.0 MB/s | **3.58x** | **6,779.2 / 6,440.2 …
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **64 B** | **18,354.8** | 2,369.9 | 1,852.2 | 13.8 | **242.0** | 64.2 | 51.7 | 30.7 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Decode L3 streams** | **1,110.7** | 1,356.0 | 1,204.2 | 1,038.7 | 1,003.8 | 684.2 | 368.2 | 305.1 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Encode L1** | 312.1 (**2.92x**) | 479.9 (`2.89x`) | 440.7 (`2.89x`) | 395.6 (`2.89x`) | 460.4 (`2.89x`) | 107.4 (`2.87x`) | 55.7 (`2.71x`) | — |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Encode L9** | 52.6 (`3.52x`) | 63.7 (`3.59x`) | 63.9 (`3.59x`) | 49.6 (`3.59x`) | 66.2 (`3.57x`) | 19.8 (`3.52x`) | 30.1 (`2.89x`) | — |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> - Single-core L3/L19 decoding (`1,110.7` / `1,068.3 MB/s`) surpasses `zstd-pure-rs`, `structured-zstd`, `zstd-rs`, `oxiarc-zstd`, and `ruzstd` and reaches **81.9% / 87.8%** of C `libzstd` (within 2.3% of `rust-zstd` on L19), while C `libzstd` remains faster on single-core long streams and 1–64 KiB short payloads.
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> Result at level 9 on Silesia: 17.1 → 40.6 MB/s (2.37×), and the ratio improved while doing it, 3.48× → 3.55×.
>
> — [dev.to/yolow92/yolowzstd-013-237x-faster-at-level-9-better-ratio-to…](https://dev.to/yolow92/yolowzstd-013-237x-faster-at-level-9-better-ratio-too-in-pure-safe-rust-248i)

> in this benchmark, 11× faster than C libzstd's zstdmt at comparable settings.
>
> — [dev.to/yolow92/yolowzstd-013-237x-faster-at-level-9-better-ratio-to…](https://dev.to/yolow92/yolowzstd-013-237x-faster-at-level-9-better-ratio-too-in-pure-safe-rust-248i)

</details>
