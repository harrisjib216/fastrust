# sirocco (pure-Rust DEFLATE, zlib and gzip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust port of libdeflate's design with zlib's levels and streaming: 2.3x to 6.4x zlib's compression speed at the same ratio, and 15% to 82% faster inflate than zlib-rs.

| | |
|---|---|
| **Beats** | zlib 1.3.2 (madler's C zlib, as flate2's zlib feature uses) for compression; zlib-rs 0.6 (flate2's zlib-rs backend) and libdeflate 1.26 for decompression. flate2's default miniz_oxide backend is in the harness but not in the published tables |
| **Claimed result** | Compression on Silesia (Apple M4), speed as a multiple of zlib at the same level: level 1 2.6x (477 MB/s), level 6 3.5x (182 MB/s), level 9 6.4x (134 MB/s), with sizes -0.3% to +0.0% vs zlib; zlib-rs is 1.8x, 2.3x and 2.5x at those levels. Canterbury level 9 17.6x; server logs 2.0x/2.5x/5.3x at levels 1/6/9. Decompression vs zlib-rs: +74% (Xeon) and +82% (M4) on outputs under 256 B, +15% and +49% on real corpora; vs libdeflate -3% and +6% on real corpora. Streaming is 13-60% faster than zlib-rs streaming inflate. |
| **Workload** | One-shot compression of each Silesia file at levels 1 to 9 (also Canterbury, server logs, 4 KiB chunks and git objects); one-shot and streaming decompression of synthetic sizes, real corpora and a git pack entry by entry |
| **Metric** | compression speed as a multiple of zlib and size relative to zlib; decompression speed difference in percent |
| **Hardware** | Apple M4 (compression and decompression); cloud Intel Xeon x86-64 (decompression) |
| **Toolchain** | cargo --release; BMI2 decode loop selected at runtime on x86 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target; no_std (no allocator needed); runtime CPU-feature dispatch for the decoder on x86-64 |
| **Install** | cargo add sirocco |
| **Links** | [repository](https://github.com/srijs/sirocco) · [documentation](https://docs.rs/sirocco) · [benchmark](https://github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5f5b/README.md) |

## Verdict

The published tables back the headline: at every zlib level it compresses Silesia to within 0.4% of zlib's size at 2.3x to 6.4x zlib's speed, and its decoder is 15% to 82% faster than zlib-rs depending on input size, while staying within a few percent of libdeflate on large inputs. All numbers are first-party, and flate2's default miniz_oxide backend is not in the README tables.

**Why tier A:** First-party, but the comparison harness (crates/compare, scripts/bench.sh) and the exact commands are public, the competitor versions are pinned, and results are given for two named CPUs (Apple M4 and an Intel Xeon) averaged over five code layouts; the rustc version is not stated.

## Use it when

- You compress or decompress DEFLATE, zlib or gzip in pure Rust and want libdeflate-class speed with streaming
- Many small streams, such as git objects or small HTTP bodies, where its small-input fast paths beat libdeflate and zlib-rs
- You need no_std without an allocator

## Skip it when

- You need zlib streams with a preset dictionary (FDICT); they are rejected
- You need the flate2 Read/Write API or a flate2 backend; sirocco has its own API
- You need libdeflate's higher-ratio levels or the best fast-level speed: at libdeflate's level 1 settings sirocco is 8% slower

## How it is fast

The decoder follows libdeflate: a word-sized bit buffer refilled without branches, Huffman tables with subtables, and a fastloop that runs while input and output are far from their ends, plus extra fast paths for small outputs (compile-time fixed-Huffman tables, a zlib-header fast path). The encoder ports libdeflate's compressor (hash chains or one-entry hash tables, lazy matching, block splitting on statistics changes, exact-cost block type choice) tuned so each level matches zlib's ratio, with lz4-style skipping through incompressible data at the fast levels.

## What it costs

- Decoder uses unsafe only to call CPU-feature-specific code; the rest is safe Rust
- A separate API to learn instead of flate2

## Problems with the evidence

- The README tables compare with zlib, zlib-rs and libdeflate; flate2's default miniz_oxide backend is in the harness but not in the published numbers
- Compression numbers are from one machine (Apple M4)
- On VCF text at levels 4 to 9 output is 3-13% larger than zlib, and on git objects up to 0.4% larger at levels 6 and 9
- Young crate (0.4.x) from one main author

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> - **Compression at zlib's levels, much faster.** Each level from 1 to 9   compresses about as well as zlib's same level (a little better, mostly)   at 2 to 6 times its speed on the Silesia corpus (see   [Compression performance](#compression-performance)). - **Fast decompression.** A table-driven decoder in the style of   libdeflate's, about as fast as libdeflate on large inputs and faster on   sm…
>
> — [github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5…](https://github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5f5b/README.md)

> sirocco against libdeflate 1.26 and zlib-rs 0.6, one-shot decompression, averaged over five code layouts (`scripts/bench.sh`; positive means sirocco is faster):  | Inputs | Intel Xeon (x86-64) vs libdeflate | vs zlib-rs | Apple M4 vs libdeflate | vs zlib-rs | | --- | --: | --: | --: | --: | | Outputs under 256 B | +20% | +74% | +42% | +82% | | Outputs of 256 B to 4 KiB | +12% | +45% | +17% | +63% …
>
> — [github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5…](https://github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5f5b/README.md)

> sirocco against zlib 1.3.2, zlib-rs 0.6 and libdeflate 1.26 on an Apple M4, compressing each file of the Silesia corpus in one call (`cargo run -p compare --release --bin compress`, best of 5 rounds; see BENCH.md). Sizes are relative to zlib's at the same level (negative is smaller), speeds are multiples of zlib's:  | Level | sirocco MB/s | sirocco size | speed | zlib-rs…
>
> — [github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5…](https://github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5f5b/README.md)

> | Inputs | Level 1 | Level 6 | Level 9 | | --- | --: | --: | --: | | Canterbury, each file | -6.1%, 2.2x | -0.6%, 3.8x | -0.9%, 17.6x | | Server logs (`scripts/fetch-corpus.sh logs`), 39 MB | -9.6%, 2.0x | -1.9%, 2.5x | -0.8%, 5.3x |
>
> — [github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5…](https://github.com/srijs/sirocco/blob/ab1e25c221f038622412c849d6f2871ce75e5f5b/README.md)

</details>
