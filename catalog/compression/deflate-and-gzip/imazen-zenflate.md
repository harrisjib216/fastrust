# zenflate (pure-Rust libdeflate port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Safe pure-Rust libdeflate port: 2x faster than miniz_oxide at level 6 and faster on decode, but flate2 on zlib-rs still decodes Silesia files faster.

| | |
|---|---|
| **Beats** | flate2 with its default miniz_oxide backend (also flate2 on zlib-rs, and C libdeflate through libdeflater) |
| **Claimed result** | 1 MB synthetic 'mixed' input on a Ryzen 9 7950X: compress at level 6 6.08 ms vs 14.63 ms for miniz_oxide and 12.12 ms for flate2 (zlib-rs) and 6.03 ms for C libdeflate; level 1 5.53 ms vs 2.81 ms for miniz_oxide; decompress 1.31 ms vs 1.81 ms (miniz_oxide) and 1.54 ms (flate2 zlib-rs). Silesia decompress: dickens 13.11 ms vs 18.48 (miniz_oxide) and 11.07 (flate2 zlib-rs); webster 66.19 vs 91.62 and 53.22 ms. Real text (dickens 10 MB): zenflate e1-e4 2.305x ratio at ~38.3 ms vs miniz_oxide L1 1.900x at 59.7 ms. |
| **Workload** | Interleaved criterion-compatible runs (n=100) compressing and decompressing two 1 MB synthetic inputs at each library's nominal levels, decompressing Silesia corpus files compressed at zenflate level 6, and a median-of-5 compression of a 10 MB dickens text. |
| **Metric** | time (median) |
| **Hardware** | AMD Ryzen 9 7950X (Linux/WSL2, shared host); per-host tables also on a Hetzner CCX63 and an Ampere Altra Neoverse N1 |
| **OS** | Linux (WSL2) |
| **Toolchain** | --release bench profile, safe build, no -C target-cpu=native; rustc version not stated |
| **Measured** | 2026-07-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86-64, ARM64, i686 and WebAssembly (runtime SIMD dispatch); no_std decode; MSRV 1.89 |
| **Install** | cargo add zenflate |
| **Links** | [repository](https://github.com/imazen/zenflate) · [documentation](https://docs.rs/zenflate) · [benchmark](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md) |

## Verdict

Against the miniz_oxide default it holds: at level 6 on 1 MB synthetic data it compresses in 6.08 ms against 14.63 ms and decompresses in 1.31 ms against 1.81 ms, and on Silesia files it decodes faster too (dickens 13.11 vs 18.48 ms). But the 'fastest Rust decoder' line comes from the synthetic inputs: on the same report's Silesia files flate2 with zlib-rs decodes faster (dickens 11.07 vs 13.11 ms, webster 53.22 vs 66.19 ms), and miniz_oxide's level 1 compresses the synthetic input faster (2.81 vs 5.53 ms), though with a worse ratio.

**Why tier C:** First-party report with the hosts, build flags (release, safe code, no target-cpu=native), contender versions and harness committed in the repository; the rustc version is not stated and the raw data file is not committed.

## Use it when

- You compress whole buffers (PNG scanlines, HTTP bodies, files that fit in memory) at level 6 or above and want libdeflate-class speed without C
- You want one library that covers fast levels through Zopfli-class archival squeezing

## Skip it when

- You need unbounded streaming compression through io::Write; the README itself points to flate2 for that
- Decode speed on real text matters most: flate2 with zlib-rs decoded every text-like Silesia file in the report faster

## How it is fast

It ports libdeflate's design: whole-buffer compression and decompression instead of a streaming state machine, hash-chain and binary-tree matchfinders with block splitting and a near-optimal parser at high levels, table-driven Huffman decoding, and SIMD Adler-32/CRC-32 picked at runtime, all in safe Rust. Buffers and compressor state are reused across calls.

## What it costs

- Compression works on in-memory buffers, so very large inputs need chunking
- miniz_oxide's level 1 is faster on easy synthetic input, at a worse ratio

## Problems with the evidence

- Measured on zenflate 0.4.0-dev; the crate is now 0.6.0
- The headline decoder ranking uses two synthetic 1 MB inputs; the Silesia table, from the same report, puts zlib-rs/flate2 ahead on most files
- Level numbers are not equivalent across libraries; the report says to compare at matched ratio
- The shared WSL2 host's Silesia aggregate section was cut for time, and the report says to re-measure before quoting externally
- An independent user, the scrunch image optimizer, measured zenflate 0.5.0 in December 2026 as oxipng's deflate back end against C libdeflate (rustc 1.100.0, AMD Ryzen 5 7600 on Linux and an Apple M3 Pro); it is not a competitor. At level 11 zenflate wrote byte-identical zlib streams on all 13 PNG fixtures but deflated 6% to 32% slower (median 17%), and whole oxipng runs took up to 7% longer; it did not test miniz_oxide or zlib-rs.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> - Hosts: lilith (AMD Ryzen 9 7950X, Zen 4, Linux/WSL2, shared), zen-train-1
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> - Build: `--release` bench profile, **safe** (default `forbid(unsafe_code)`, no `unchecked`),   **no** `-C target-cpu=native` (runtime SIMD dispatch only)
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | zenflate | 5.53 ms | 6.08 ms | 6.53 ms | 8.31 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | libdeflate (C) | 4.95 ms | 6.03 ms | 6.85 ms | 17.02 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | flate2 (zlib-rs) | 5.65 ms | 12.12 ms | 15.41 ms | 14.11 ms (L9) |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | miniz_oxide | 2.81 ms | 14.63 ms | 15.97 ms | 15.33 ms (L9) |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | zenflate | 45.9 µs | 35.5 µs | **1.31 ms** | **1.51 ms** |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | flate2 (zlib-rs) | 37.9 µs | 31.1 µs | 1.54 ms | 1.73 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | miniz_oxide | 89.0 µs | 69.2 µs | 1.81 ms | 2.10 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> On realistic data (mixed/photo) zenflate is the fastest Rust decoder
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | file | zenflate | libdeflate | zlib-rs | flate2 | fdeflate | zune-inflate | miniz_oxide | yazi | libflate |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | dickens | 13.11 | 8.67 | 11.30 | 11.07 | 13.33 | 11.84 | 18.48 | 20.98 | 34.85 |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | webster | 66.19 | 45.93 | 54.06 | 53.22 | 65.40 | 64.97 | 91.62 | 108.04 | 141.88 |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | zenflate/e1-e4 | 4,422,807 | 2.305x | ~38.3 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | miniz_oxide/L1 | 5,363,862 | 1.900x | 59.7 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | zenflate | 0.4.0-dev (this commit) | Rust, compress + decompress |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> If you need to compress a multi-gigabyte stream through a `Write` pipe in constant memory without buffering chunks, [`flate2`](https://crates.io/crates/flate2) (`zlib-rs` or `miniz_oxide` backend) is a great fit.
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/README.md)

> zenflate 0.5.0 as oxipng's deflate back end (#183), against C libdeflate, on the rig and on an M3 Pro.
>
> — [github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e7…](https://github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e730d13f3606/docs/benchmarks/2026-12-05-zenflate.md)

> Machines: the rig, AMD Ryzen 5 7600 (6 cores, 12 threads), Linux x86-64; and an Apple M3 Pro (12 cores), macOS, quiet (no other test run).
>
> — [github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e7…](https://github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e730d13f3606/docs/benchmarks/2026-12-05-zenflate.md)

> | `screenshot.png` | 2007 ms | 2177 ms | 1.08 |
>
> — [github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e7…](https://github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e730d13f3606/docs/benchmarks/2026-12-05-zenflate.md)

> The deflate alone is 6% to 32% slower (median 17%), as in the survey.
>
> — [github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e7…](https://github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e730d13f3606/docs/benchmarks/2026-12-05-zenflate.md)

> zenflate wrote the same zlib stream on all 13 fixtures.
>
> — [github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e7…](https://github.com/pedrosousa13/scrunch/blob/4d8fa74c50bc6a55f6cb303a0435e730d13f3606/docs/benchmarks/2026-12-05-zenflate.md)

</details>
