# fastpfor (pure-Rust FastPFor integer compression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (optional C++ wrappers)` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust FastPFor that encodes in 1.26x to 1.54x fewer cycles than the C++ original and decodes in 1.06x to 1.53x fewer, with compatible output.

| | |
|---|---|
| **Beats** | The original C++ FastPFor library (FastPFor and SIMDFastPFor codecs) built with -march=native, called through the crate's cpp feature |
| **Claimed result** | CPU cycles per value, Rust vs C++. Encode: sequential u32 128 5.43 vs 8.13 (1.50×), u32 256 5.07 vs 7.74 (1.53×), u64 128 7.38 vs 9.33 (1.26×), u64 256 6.30 vs 8.56 (1.36×); interleaved u32 128 5.02 vs 7.19 (1.43×), u32 256 4.44 vs 6.85 (1.54×). Decode: sequential u32 128 1.21 vs 1.85 (1.53×), u32 256 1.29 vs 1.63 (1.26×), u64 128 2.49 vs 3.76 (1.51×), u64 256 2.45 vs 3.69 (1.51×); interleaved u32 128 1.02 vs 1.09 (1.06×), u32 256 0.92 vs 1.05 (1.15×). Interleaved u64 has no C++ counterpart. |
| **Workload** | Encode and decode 131,172 values (two 65,536-value pages plus a partial block) mixing small, clustered, ascending, sparse and large values, plus values wider than 32 bits for u64; three runs of just bench perf pinned to one core, median reported |
| **Metric** | CPU cycles per value (hardware counters via perf stat) |
| **Hardware** | Intel Core i9-10885H laptop |
| **OS** | Linux (perf stat) |
| **Toolchain** | Rust default Auto kernels (AVX2 detected at runtime for the sequential format, SSE2 for interleaved); C++ FastPFor built with -march=native; rustc version not stated |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; SIMD kernels on x86_64 (AVX2, SSE2) and little-endian aarch64 (NEON) |
| **Install** | cargo add fastpfor |
| **Links** | [repository](https://github.com/fast-pack/FastPFOR-rs) · [documentation](https://docs.rs/fastpfor) · [benchmark](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md) |

## Verdict

In the README's perf-counter runs on an i9-10885H, the pure-Rust codecs used fewer cycles per value than the C++ library in every configuration C++ supports: 1.26x to 1.54x on encode, 1.26x to 1.53x on sequential decode, and 1.06x to 1.15x on interleaved decode, while writing byte-identical streams to the scalar C++ FastPFor codec.

**Why tier C:** First-party, though thorough: the just recipe, hardware, C++ build flags, input mix and run count (median of three, pinned core) are stated and CI reruns an instruction-count version on every pull request. The rustc version is not given.

## Use it when

- Compressing sorted or small-valued integer arrays such as posting lists, IDs or column data, especially if you would otherwise link the C++ library
- You need to read or write streams produced by C++ FastPFor or SIMDFastPFor

## Skip it when

- Values are high-entropy 32- or 64-bit integers, where bit packing saves little
- You need a general byte compressor; this only handles integer arrays

## How it is fast

Values are bit-packed per block at the smallest width that covers most of them, with outliers patched in as exceptions. The crate has unrolled packing kernels for every bit width, chosen at runtime: AVX2 for the sequential format and SSE2 or NEON for the interleaved format that matches C++ SIMDFastPFor.

## What it costs

- The interleaved u64 kernels add about 140 KB of code
- Sequential and interleaved streams are not interchangeable, and decoding one as the other silently produces wrong output

## Problems with the evidence

- One laptop; the README warns a single run can be a third slower than the median
- On the sequential format, Rust's AVX2 kernels are compared with the C++ scalar FastPFor codec, because C++ has no SIMD version of that format; the like-for-like SIMD comparison (interleaved) shows the smallest decode gap, 1.06x to 1.15x
- The table changed with a performance commit on 2026-12-07 and may move again

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Rust is faster in every configuration that C++ supports: it encodes in 1.3-1.5× fewer cycles, and decodes the sequential format in 1.3-1.5× fewer cycles and the interleaved format in 1.1-1.2× fewer. C++ has no 64-bit `SIMDFastPFor`, so interleaved `u64` has no C++ counterpart.
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

> | Sequential  | `u32` | 128   |         5.43 | 8.13 |        1.50× |         1.21 | 1.85 |        1.53× | | Sequential  | `u32` | 256   |         5.07 | 7.74 |        1.53× |         1.29 | 1.63 |        1.26× | | Sequential  | `u64` | 128   |         7.38 | 9.33 |        1.26× |         2.49 | 3.76 |        1.51× | | Sequential  | `u64` | 256   |         6.30 | 8.56 |        1.36× |         2.45 …
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

> **How this was measured:** three runs of `just bench perf` (hardware counters through `perf stat`, pinned to one core) on an Intel i9-10885H laptop, with the C++ library built with `-march=native` and called through the `cpp` feature's wrappers. Each run encodes and decodes 131,172 values (two 65,536-value pages plus a partial block), a mix of small, clustered, ascending, sparse (many exceptions),…
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

> The Rust `FastPFor` codecs, scalar **and** `Simd`, write byte-identical streams, and those streams are identical to the **non-SIMD** C++ `FastPFor` codec (`CppFastPFor128` / `CppFastPFor256`) for both `u32` and `u64`.
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

> | C++ equivalent              | `FastPFor`, `u32` and `u64`                              | `SIMDFastPFor`, `u32` only                                | | SIMD on `x86_64`            | AVX2, detected at runtime; portable on older CPUs        | SSE2: every `x86_64` CPU, no detection                    |
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

> | Code size (`u64`)           | smaller                                                  | about 140 KB more: unrolled kernels for each of 64 widths |
>
> — [github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3e…](https://github.com/fast-pack/FastPFOR-rs/blob/1255297fc6a3582b01dbc5c1c8f3ebacfda7f73c/README.md)

</details>
