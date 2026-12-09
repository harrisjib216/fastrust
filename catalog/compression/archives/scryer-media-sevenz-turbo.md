# sevenz-turbo (7z archive reader and writer; fork of sevenz-rust2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Performance fork of sevenz-rust2: 1.5x to 3.1x faster than it, LZMA2 decode at 7-Zip parity, with C, assembly and unsafe code.

| | |
|---|---|
| **Beats** | sevenz-rust2 0.22.2 (the Rust 7z crate it forked) and the official 7-Zip 26.04 binary |
| **Claimed result** | README, reference time / sevenz-turbo time, geometric mean: Sapphire Rapids vs 7-Zip decode 1.28, encode 1.57, vs sevenz-rust2 decode 1.52, encode 3.10; Graviton4 1.15, 1.48, 1.62, 2.89. Rows: decode/st/T1 1.011 (LZMA2 single stream, parity); encode/payload-sub/L5/T1 2.390, but encode/payload-sub/L5/Tall 0.999; encode/tree/L5/Tall/non-solid 12.1 and encode/kdf-tree/L5/Tall/non-solid 25.1 on Sapphire Rapids. |
| **Workload** | Decode and encode 7z archives across LZMA2 (single stream and parallel), near-incompressible data, AES-256, BCJ/BCJ2/ARM64/delta filters, PPMd, stored and non-solid trees, levels 1 to 9, one thread to all 16; median of 3 timed runs after a warm-up. |
| **Metric** | time ratio (reference wall time / sevenz-turbo wall time, geometric mean over rows); CPU time and peak RSS |
| **Hardware** | Intel Xeon Platinum 8488C (Sapphire Rapids, c7i.4xlarge) and AWS Graviton4 (c8g.4xlarge), 16 threads each, idle |
| **OS** | Linux |
| **Toolchain** | rustc 1.97.1, release profile, default features (aws-lc-rs crypto) |
| **Measured** | 2026-10-21 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86_64 and aarch64 with assembly kernels; pure-Rust fallback for every algorithm; WebAssembly features |
| **Install** | cargo add sevenz-turbo |
| **Links** | [repository](https://github.com/scryer-media/sevenz-turbo) · [documentation](https://docs.rs/sevenz-turbo) · [benchmark](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md) |

## Verdict

A detailed first-party run on two AWS hosts backs the claims with honest qualifiers: against sevenz-rust2 it decodes 1.52x and 1.62x faster and encodes 2.89x to 3.10x faster (geometric means). Against 7-Zip the averages (1.15x to 1.28x decode, 1.48x to 1.57x encode) are pulled up by specific rows, which the README says: LZMA2 decoding is within 5% of 7-Zip, multi-threaded L5 to L9 encodes are at parity, and the encode mean includes non-solid tree rows that run 12x to 25x faster.

**Why tier A:** First-party, but with the harness in the repository, pinned rustc 1.97.1, named CPUs and instance types, 3 timed repeats after a warm-up and per-row tables for wall time, CPU time and memory.

## Use it when

- You read or write 7z archives from Rust and sevenz-rust2 is the bottleneck
- You write non-solid or encrypted archives with many files, where its parallel encode is far ahead of 7-Zip

## Skip it when

- You need a pure-Rust, unsafe-free dependency: the defaults pull in C (AWS-LC) and assembly; the pure-Rust build is slower
- You expect it to beat 7-Zip at LZMA2 decoding; it is at parity there

## How it is fast

It replaces sevenz-rust2's pure-Rust codecs with tuned kernels (lzma-turbo, crc-turbo, ppmd-turbo, bzip2-turbo, AWS-LC for AES and SHA-256), some in assembly ported from 7-Zip, decodes LZMA2 archives written in independent chunks on several threads, and compresses the files of a non-solid archive in parallel, which 7-Zip does on one thread.

## What it costs

- Default build needs a C compiler; bzip2 support is LGPL unless bzip2-permissive is chosen
- One decode thread unless asked, so library users must opt into parallelism

## Problems with the evidence

- First-party measurements; no independent benchmark found
- Geometric means mix very different rows; the large encode ratios come from parallel non-solid encoding and single-thread L5 to L9 rows
- sevenz-turbo uses more memory than 7-Zip for multi-threaded decoding of stored and non-solid archives (7-Zip uses 0.5x to 0.7x as much)
- Measured with sevenz-turbo 0.29.2; the crate is now 0.31

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Measured with sevenz-turbo 0.29.2 against 7-Zip 26.04 and sevenz-rust2 0.22.2 on two idle machines, 2026-10-21.
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/README.md)

> | Sapphire Rapids | 16 | 1.28 | 1.57 | 0.97 | 1.52 | 3.10 | 1.32 | | Graviton4 | 16 | 1.15 | 1.48 | 0.98 | 1.62 | 2.89 | 1.36 |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/README.md)

> - LZMA2 decoding is within 5% of 7-Zip at every thread count on both   machines. The decode average is above 1.00 because of encrypted, stored,   PPMd and non-solid archives.
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/README.md)

> - Memory: sevenz-turbo holds more than 7-Zip when decoding stored and   non-solid archives on several threads (0.5 to 0.7)
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/README.md)

> 3 timed repeats after 1 warm-up, medians
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> release profile, rustc 1.97.1
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> | Sapphire Rapids | Intel Xeon Platinum 8488C (Sapphire Rapids, AVX-512) | 16 | Linux, c7i.4xlarge | 7-Zip (z) 26.04 (x64) | | Graviton4 | AWS Graviton4 (Neoverse V2, SVE2) | 16 | Linux, c8g.4xlarge | 7-Zip (z) 26.04 (arm64) |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> | `decode/st/T1` | 1.011 | 1.011 | 1.034 | 1.003 | 1.003 | 1.041 |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> | `encode/payload-sub/L5/T1` | 2.390 | 2.390 | 0.993 | 2.133 | 2.142 | 0.995 | | `encode/payload-sub/L5/Tall` | 0.999 | 0.991 | 0.998 | 1.040 | 1.019 | 0.999 |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> | `encode/tree/L5/Tall/non-solid` | 12.1 | **0.696** | **0.339** | 13.3 | 0.995 | **0.322** |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> | `encode/kdf-tree/L5/Tall/non-solid` | 25.1 | 1.451 | **0.621** | 12.0 | 1.846 | **0.613** |
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

> Archive size ratio (7-Zip bytes / sevenz-turbo bytes at the same settings) is 1.000 on every encode row on both hosts except the `kdf-tree` rows
>
> — [github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebda…](https://github.com/scryer-media/sevenz-turbo/blob/e2ae45e0c59fe12cd7639ebdafe0e569b67e1fe7/docs/benchmarks.md)

</details>
