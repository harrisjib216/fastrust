# mzstd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Safe-Rust Zstandard writing byte-identical frames to C zstd; roughly C speed on large inputs, much faster on tiny ones, slightly slower to decompress.

| | |
|---|---|
| **Beats** | zstd 1.5.7, the C reference library (what the zstd crate binds) |
| **Claimed result** | Median over eight datasets, including empty and tiny inputs: compression 1.216× zstd 1.5.7's speed, decompression 1.521×. lzbench on silesia.tar, mzstd vs zstd 1.5.7: level 22 compress 2.44 vs 2.17 MB/s; level 1 compress 640 vs 654 MB/s, decompress 2039 vs 2132 MB/s; compression 4.9-24.7% faster at levels 11, 15, 18 and 22 and 1.1-2.4% slower at levels 1, 2 and 5; decompression 3.4-6.4% slower from level 1 up |
| **Workload** | lzbench in-memory compression and decompression of the 211 MB silesia.tar as one frame, levels --fast=5 to 22, one pinned thread, best of three rounds; plus the project's own harness of eight datasets from empty to large, with construction, allocation and disposal timed |
| **Metric** | throughput (MB/s) and speed ratio vs zstd (median of per-dataset ratios) |
| **Hardware** | AMD Ryzen 9 7950X VDS (KVM, host shared with other tenants), one pinned thread |
| **Toolchain** | lzbench 2.4.1 (a6fa8aa), gcc 15.2, C and Rust codecs built with -march=native; Rust version not stated |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; no_std with alloc; Rust 1.89 or later |
| **Install** | cargo add mzstd |
| **Links** | [repository](https://github.com/M-Compressors/mzstd) · [documentation](https://m-compressors.github.io/mzstd/) · [benchmark](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md) |

## Verdict

The headline medians (1.216x compression, 1.521x decompression speed) weight empty and tiny inputs equally with real data, and that is where mzstd is much faster. On the 211 MB silesia.tar in lzbench, built with the same compiler and flags, compression is 4.9-24.7% faster only at levels 11-22, within about 1% at the fast levels and 1.1-2.4% slower at levels 1, 2 and 5. Decompression is 3.4-6.4% slower from level 1 up. That is parity with C for large inputs, not a general speedup. Safe Rust with byte-identical output is the real gain.

**Why tier C:** Detailed first-party runs: lzbench commit, gcc version, -march=native, machine and date stated, raw outputs published. The Rust compiler version is not stated, and the host is a shared VDS whose results move by up to 33 points between rounds at some levels.

## Use it when

- You want zstd without C code or unsafe in your build, with output identical to the C library
- Many small payloads, where per-call setup dominates and mzstd is much faster
- High compression levels (11 and up), where it compressed 4.9-24.7% faster on silesia.tar

## Skip it when

- Decompression-heavy workloads on large inputs: 3.4-6.4% slower than C from level 1 up
- You need zstd features beyond what the port covers, or the C library's long track record

## How it is fast

A port of the zstd 1.6.0 encoder with an independent decoder, in safe Rust with optional SIMD through fearless_simd. The benchmark times construction, allocation and disposal with each call, and mzstd's lower setup cost is where empty and tiny inputs gain most; on large inputs its speed is at parity with C.

## What it costs

- Young 0.2.x crate compared with the C library
- Compared against zstd 1.5.7 while porting the 1.6.0 encoder

## Problems with the evidence

- Headline medians include empty and tiny inputs and weight them equally with large ones
- Shared virtual host: the README says compression from level 5 up moves by up to 33 points between rounds
- Run by the authors; Rust compiler version not stated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Measured against 1.5.7, it reaches a median 1.216× its speed across the comparison corpus; decompression reaches 1.521×.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> These medians include empty and tiny inputs.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> Each value is the median of per-dataset ratios across eight equally weighted datasets, including empty and tiny inputs.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> **Recorded 2026-11-12 · mzstd 0.2.14 · AMD Ryzen 9 7950X (KVM, host shared with other tenants) · cold one-shot APIs.**
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> (lzbench 2.4.1, gcc 15.2, C and Rust codecs built with `-march=native`)
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> pinned to one thread of an AMD Ryzen 9 7950X VDS, with `-t8,8`, in three rounds on 2026-11-12.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> | -22 | **2.44 MB/s** | 2.17 MB/s | 1524 MB/s | **1628 MB/s** | 24.67 |
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> | -1 | 640 MB/s | **654 MB/s** | 2039 MB/s | **2132 MB/s** | 34.53 |
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> rounds compresses 4.9-24.7% faster than zstd at levels 11, 15, 18 and 22,
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> and 1.1-2.4% slower at levels 1, 2 and 5.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

> 3.4-6.4% slower from level 1 up. Compression from level 5 up moves by up to 33 points between rounds on this shared host.
>
> — [github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4…](https://github.com/M-Compressors/mzstd/blob/0ef7201a15727b4b7bbe8694466d0e4a4de4fd42/README.md)

</details>
