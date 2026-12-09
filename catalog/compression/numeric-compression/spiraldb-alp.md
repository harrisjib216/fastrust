# alp (Adaptive Lossless floating-Point compression in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust ALP and ALP-RD floating-point encoders used by Vortex; said to compress 20-50% faster than the C++ original, with no data shown.

| | |
|---|---|
| **Beats** | The C++ ALP reference implementation by the paper's authors (cwida/ALP) |
| **Claimed result** | 20% to 50% higher compression throughput than the C++ implementation, depending on the frequency of patched values |
| **Workload** | ALP encoding of f64 arrays (compression only) |
| **Metric** | compression throughput |
| **Measured** | 2025-03 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target |
| **Install** | cargo add alp |
| **Links** | [repository](https://github.com/spiraldb/alp) · [documentation](https://docs.rs/alp) · [benchmark](https://spiraldb.com/blog/alp-rust-is-faster-than-c) |

## Verdict

SpiralDB's post says its Rust port compresses 20% to 50% faster than the C++ original, depending on how many values need patches, and explains why: Rust's defined float-to-int casts let it skip the C++ 'SAFE' check for NaN, infinities and -0.0. The post publishes no timings, datasets, hardware or compiler versions, and the repository tracks only its own kernels on CodSpeed with no C++ comparison, so the figure cannot be checked.

**Why tier D:** A first-party percentage range in a blog post with no data, method or hardware.

## Use it when

- You want ALP-encoded floats in Rust without binding C++, for example to feed frame-of-reference and bit-packing

## Skip it when

- You need a measured speed advantage over the C++ ALP: none is published
- General-purpose compression of opaque bytes: ALP only prepares floats for further integer encoding

## How it is fast

Rust defines float-to-int casts (NaN and -0.0 to 0, infinities saturate), so together with a bitwise round-trip comparison the encoder needs no separate branch for impossible-to-encode values, which the C++ code adds behind its SAFE template flag.

## What it costs

- 0.0.x crate; output must still be bit-packed to save space

## Problems with the evidence

- No published numbers behind the 20-50% claim
- Only compression throughput is claimed; decompression is not discussed

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> This reminded us of our recent work on Adaptive Lossless Floating Point compression , and how our port from C++ to Rust actually is 20-50% faster.
>
> — [spiraldb.com/blog/alp-rust-is-faster-than-c](https://spiraldb.com/blog/alp-rust-is-faster-than-c)

> Combined, this results in 20% to 50% increase in compression throughput (depending on frequency of patched values).
>
> — [spiraldb.com/blog/alp-rust-is-faster-than-c](https://spiraldb.com/blog/alp-rust-is-faster-than-c)

> our Rust implementation can avoid the undefined-behavior checks required in C++, while still correctly testing whether a value round-trips the encode and decode functions.
>
> — [spiraldb.com/blog/alp-rust-is-faster-than-c](https://spiraldb.com/blog/alp-rust-is-faster-than-c)

> Published Mar 17, 2025
>
> — [spiraldb.com/blog/alp-rust-is-faster-than-c](https://spiraldb.com/blog/alp-rust-is-faster-than-c)

> Results are tracked on [CodSpeed](https://app.codspeed.io/spiraldb/alp).
>
> — [github.com/spiraldb/alp/blob/c2d9bf009d4fd34bed0b907606ef199d15da3f…](https://github.com/spiraldb/alp/blob/c2d9bf009d4fd34bed0b907606ef199d15da3f7b/README.md)

> The code was written in [C++](https://github.com/cwida/ALP) and integrated into DuckDB.
>
> — [github.com/spiraldb/alp/blob/c2d9bf009d4fd34bed0b907606ef199d15da3f…](https://github.com/spiraldb/alp/blob/c2d9bf009d4fd34bed0b907606ef199d15da3f7b/README.md)

</details>
