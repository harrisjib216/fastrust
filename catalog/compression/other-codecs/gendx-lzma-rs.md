# lzma-rs (pure-Rust LZMA/xz decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Pure-Rust LZMA, LZMA2 and .xz decoder written for clarity; decompresses 3.5x to 4.1x slower than C liblzma through xz2.

| | |
|---|---|
| **Beats** | xz2 0.1.7, bindings to the C liblzma through lzma-sys 0.1.20, at preset 6 |
| **Claimed result** | None: decompression 30.10 vs 104.80 MiB/s on an AMD EPYC 9454P, 23.14 vs 94.66 MiB/s on an Intel Xeon W-2295 and 31.16 vs 111.74 MiB/s on a Core i5-1240P, 3.5x to 4.1x slower than xz2 (ratios derived from page data). Compression 33.35 vs 4.02 MiB/s on the EPYC, but at a 2.11 ratio against 4.82. |
| **Workload** | Compress and decompress a 1.9 GB Ubuntu 24.04 (noble) cloud image with all-zero 1 MiB stripes removed, in memory, in 256 MiB chunks; xz2 at preset 6 (.xz), lzma-rs's lzma_compress and lzma_decompress (.lzma). |
| **Metric** | throughput |
| **Hardware** | AMD EPYC 9454P (Hetzner AX162-R), Intel Xeon W-2295, 12th Gen Intel Core i5-1240P laptop |
| **Toolchain** | cargo build --release; rustc not stated; lzma-rs 0.3.0, xz2 0.1.7, lzma-sys 0.1.20 |
| **Measured** | 2026-02-04 |
| **Last commit** | 2024-05-06 |
| **Platforms** | Any Rust target (pure Rust, unsafe forbidden) |
| **Install** | cargo add lzma-rs |
| **Links** | [repository](https://github.com/gendx/lzma-rs) · [documentation](https://docs.rs/lzma-rs) · [benchmark](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md) |

## Verdict

In an independent 2026 run on three CPUs, lzma-rs decompressed 3.5x to 4.1x slower than xz2's C liblzma. Its compression only looks faster because its encoder emits byte literals and stops at a 2.11 ratio against liblzma's 4.82.

**Why tier A:** Independent public benchmark (pykello/rust-compression, crate versions pinned in Cargo.lock, built with cargo build --release) with three named CPUs; no rustc version stated.

## Use it when

- You need to read .lzma or .xz data on a target without a C toolchain and decoding speed is secondary

## Skip it when

- Decompression speed matters: xz2 or liblzma (C bindings) decoded 3.5x to 4.1x faster
- You need real LZMA compression: the encoder only emits literals, so its output was more than twice the size of liblzma's

## How it is fast

It is not faster, and does not claim to be: its README says it focuses on clarity. The decoder is safe Rust without liblzma's hand-tuned range-decoder loops, and the encoder is a literal-only placeholder that does no match finding.

## What it costs

- Supports only a subset of the .xz format
- No useful encoder: compression ratio 2.11 against liblzma's 4.82 on the same image

## Problems with the evidence

- Each library decoded its own output: lzma-rs a literal-only stream, xz2 a preset-6 .xz stream, so the decode work is not identical
- One input file; the number of runs per result and the rustc version are not stated
- lzma-rs has had no release since 0.3.0 (January 2023)
- Newer pure-Rust ports make stronger claims without published numbers: the xz crate (a c2rust port of xz) says it is a little faster than C, and lzma-rust2 removed its chart-only comparison with liblzma in September 2026 as outdated

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-05</summary>

> Results on Hetzner AX162-R (AMD EPYC 9454P)
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | xz2 (lzma)           |   4.82 |             4.02 |             104.80 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | lzma-rs              |   2.11 |            33.35 |              30.10 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> Results on an auction Hetzner server with Intel Xeon W-2295
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | xz2 (lzma)           |   4.82 |             3.73 |              94.66 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | lzma-rs              |   2.11 |            32.87 |              23.14 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> Result on my laptop (12th Gen Intel Core i5-1240P)
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | xz2 (lzma)           |   4.82 |             4.48 |             111.74 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> | lzma-rs              |   2.11 |            35.60 |              31.16 |
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> wget https://cloud-images.ubuntu.com/noble/20260108/noble-server-cloudimg-amd64.img
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/results/ubuntu-noble.md)

> Large inputs are processed in 256 MiB chunks to avoid excessive memory usage.
>
> — [github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf3…](https://github.com/pykello/rust-compression/blob/3e9e4e749e3370408236ef2cf31ac6120462596c/README.md)

> This project is a decoder for LZMA and its variants written in pure Rust, with focus on clarity.
>
> — [github.com/gendx/lzma-rs/blob/1f14478def43b8ea0d27a6b3db88bb307aafd…](https://github.com/gendx/lzma-rs/blob/1f14478def43b8ea0d27a6b3db88bb307aafd18a/README.md)

> For now, there is also a dumb encoder that only uses byte literals, with many hard-coded constants for code simplicity.
>
> — [github.com/gendx/lzma-rs/blob/1f14478def43b8ea0d27a6b3db88bb307aafd…](https://github.com/gendx/lzma-rs/blob/1f14478def43b8ea0d27a6b3db88bb307aafd18a/README.md)

> it is a little faster in current benchmarks.
>
> — [github.com/youknowone/xz-rs/blob/fe27f835a08be9506483eb1084acec00b5…](https://github.com/youknowone/xz-rs/blob/fe27f835a08be9506483eb1084acec00b5a81649/README.md)

</details>
