# hyper64 (SIMD Base64 encoder/decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD Base64 crate with a base64::Engine-compatible API, measured 3-4x faster than the base64 crate's 0.22 scalar engine, but not against base64 0.23's own SIMD engine or other SIMD crates.

| | |
|---|---|
| **Beats** | The base64 crate 0.22 with its scalar GeneralPurpose engine (STANDARD) |
| **Claimed result** | Criterion, against base64 0.22: encode 64 B 863 MiB/s vs 1.23 GiB/s (+42%), 1 KiB 2.15 vs 7.22 GiB/s (3.35x), 64 KiB 2.32 vs 10.20 GiB/s (4.40x); decode 64 KiB 1.96 GiB/s vs 7.91 GiB/s allocating (6.78 GiB/s in place), -80.6% CPU time. |
| **Workload** | Criterion micro-benchmarks encoding and decoding 64-byte, 1 KiB and 64 KiB buffers with the standard alphabet. |
| **Metric** | throughput (GiB/s) and time per call |
| **Hardware** | "standard x86_64 hardware" (CPU not named) |
| **Toolchain** | Edition 2024, MSRV 1.89 (rustc and target features used not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-06 |
| **Platforms** | x86_64 (AVX-512BW, AVX2, SSSE3), aarch64 NEON and wasm32 SIMD128 with runtime detection; no_std |
| **Install** | cargo add hyper64 |
| **Links** | [repository](https://github.com/glastor-core/hyper64) · [documentation](https://docs.rs/hyper64) · [benchmark](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md) |

## Verdict

Against base64 0.22's scalar engine the README reports 3.35x-4.40x faster encoding at 1-64 KiB and about 4x faster decoding, which is in line with other SIMD Base64 crates. But it compares only with 0.22: base64 0.23 (July 2026) added its own AVX2/NEON engine, which the README's 'Scalar only' row ignores, and the repository's comparison bench also times base64-simd without reporting it. Its ~10 GiB/s at 64 KiB is well below base64-turbo's published figures.

**Why tier C:** First-party Criterion numbers with public bench code, but 'standard x86_64 hardware' is the only description of the machine and no rustc version or target features are given.

## Use it when

- You are on base64 0.22 or earlier, encode or decode kilobyte-and-larger payloads, and want a SIMD engine behind a compatible API
- You need in-place decoding or no_std SIMD with runtime CPU detection

## Skip it when

- You can move to base64 0.23 and construct its Simd engine, which gives a similar speedup in the default crate
- You need the fastest option: base64-turbo and base64-simd publish equal or higher throughput
- Your payloads are tens of bytes, where the gain is about 40%

## How it is fast

Encodes and decodes 32-64 input bytes per step with AVX-512BW, AVX2, SSSE3, NEON or WASM SIMD selected at runtime, writes into spare Vec capacity instead of zero-filling first, and offers in-place decoding so no output buffer is allocated.

## What it costs

- A young crate (0.2) with a large surface (streams, serde, tokio adapters, const fn) and unsafe SIMD code
- Compatibility with base64's Engine API is claimed, not tested against base64's own test suite

## Problems with the evidence

- Compared only with base64 0.22; base64 0.23.0 added SIMD engines, so the README's 'Scalar only' description of the base64 crate is out of date
- benches/comparison.rs also times base64-simd, but those results aren't published
- No CPU model, rustc version or target features; which SIMD tier ran is unknown
- Marketing claims beyond the benchmark (constant-time execution, 10-25 GiB/s sustained) aren't backed by published measurements

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | **64 Bytes** | 863 MiB/s (70.6 ns) | **1.23 GiB/s** (48.3 ns) | **+42% throughput** |
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> | **1 KiB** | 2.15 GiB/s (442.4 ns) | **7.22 GiB/s** (132.1 ns) | **3.35x faster (+235%)** |
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> | **64 KiB** | 2.32 GiB/s (26.2 µs) | **10.20 GiB/s** (5.98 µs) | **4.40x faster (+340%)** |
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> | **64 KiB** | 1.96 GiB/s (31.0 µs) | **6.78 GiB/s** (8.99 µs) | **7.91 GiB/s** (7.71 µs) | **-80.6% CPU Time** |
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> Benchmarks measured on standard x86_64 hardware via [Criterion.rs](https://github.com/bheisler/criterion.rs) comparing `hyper64` against `crates.io/crates/base64` (v0.22):
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> | **Vectorized SIMD Engine** | ❌ Scalar only (~2 GB/s) |
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/README.md)

> let s = base64_simd::STANDARD.encode_to_string(black_box(data));
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/benches/comparison.rs)

> base64-simd = "0.8"
>
> — [github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba…](https://github.com/glastor-core/hyper64/blob/6036270ba09e6e78304a2fe8671dba88c606392c/Cargo.toml)

> Added SIMD-accelerated engines behind the default-on `simd-unsafe` feature: `Simd` picks the best instruction set at runtime (AVX2 on `x86_64`, NEON on `aarch64`)
>
> — [github.com/marshallpierce/rust-base64/blob/0695a61d83f568f4892ac303…](https://github.com/marshallpierce/rust-base64/blob/0695a61d83f568f4892ac3036001925a9b5c375b/RELEASE-NOTES.md)

</details>
