# varint-simd (SIMD LEB128 varints)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> SSSE3/AVX2 varint (LEB128) encoder and decoder measured 2x to 4x faster than prost's varint decoding, on x86_64 built with target-cpu only.

| | |
|---|---|
| **Beats** | prost's varint encoder and decoder (copied into the benchmark in December 2020), also integer-encoding 2.1 and rustc's LEB128 code |
| **Claimed result** | Decode, millions of integers per second on an i7-8850H: u8 554.81 (unsafe) and 283.26 (safe) vs 131.42 for prost and 116.59 for integer-encoding-rs; u32 482.95 and 332.11 vs 196.05; u64 330.86 and 277.65 vs 97.585; batched 8x u8 896.32. Encode u64 303.72 vs 46.456 (prost) and 78.153 (integer-encoding-rs). On a Ryzen 5 2600X: decode u32 293.88 and 235.92 vs 150.05 (prost), batched 8x u8 1,106.50. Ratios 2.0x-4.3x unsafe decode across both CPUs, 1.6x-2.9x safe decode and 3.5x-6.5x encode vs prost (derived from page data) |
| **Workload** | Decoding and encoding sequences of random integers bounded by each integer size (u8 to u64), one value at a time, plus a batched interface that decodes 2, 4 or 8 adjacent varints per call. |
| **Metric** | throughput (millions of integers per second) |
| **Hardware** | Intel Core i7-8850H (2018 15-inch MacBook Pro); AMD Ryzen 5 2600X at 4.125 GHz |
| **Toolchain** | -C target-cpu=native with the native-optimizations feature; rustc version not stated |
| **Measured** | 2021-01-01 |
| **Last commit** | 2024-09-02 |
| **Platforms** | x86_64 with SSSE3 or newer only, enabled at compile time; no ARM or scalar fallback |
| **Install** | cargo add varint-simd, and set target-cpu in .cargo/config.toml |
| **Links** | [repository](https://github.com/as-com/varint-simd) · [documentation](https://docs.rs/varint-simd) · [benchmark](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md) |

## Verdict

In the January 2021 tables it decoded 2.0x to 4.3x faster than prost with its unchecked interface, 1.6x to 2.9x with the safe one, and encoded 3.5x to 6.5x faster. It only builds with SSSE3 or newer enabled through target-cpu, all numbers use native optimizations, and none were rerun on current baselines.

**Why tier A:** Public criterion benchmark in the repository; the CPUs and the native target-cpu build are stated, though not the rustc version.

## Use it when

- A protobuf, Avro or custom LEB128 decoder is the hot path and you deploy to known x86_64 hardware
- You can set target-cpu for the build and, for the unchecked interface, trust the input

## Skip it when

- You ship to ARM, wasm or generic x86_64 builds; it will not compile without SSSE3 enabled
- You are a library crate; target-cpu and native-optimizations are the final binary's decision
- Varints are a small share of your decode time; prost's decoder is already unrolled

## How it is fast

It loads 16 bytes into a vector register, finds the terminating byte with a movemask and a count of trailing zeros, and strips the continuation bits with shuffles or PDEP instead of a byte-at-a-time loop. Code is specialized at compile time for the target integer width so short integers take short paths, and the batched decoder pulls 2 to 8 varints out of one load.

## What it costs

- Lots of unsafe code, per the README
- The fastest numbers use the unchecked interface, which skips overflow and bounds checks and can truncate values
- native-optimizations must stay off on AMD Zen 1 to Zen 2, where PDEP and PEXT run in microcode

## Problems with the evidence

- Numbers are from January 2021 on 2018-era CPUs, and the decode benchmark was rewritten in 2022 without updating the README
- The baselines are copies of prost's and rustc's code taken in December 2020 and integer-encoding 2.1; current versions were not measured
- Random integers spread evenly over each type's range, so u64 inputs are mostly long varints; real protobuf fields skew short

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> The benchmarks below reflect the performance of decoding and encoding a sequence of random integers bounded by each integer size. All benchmarks are run with native optimizations.
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> ### Intel Core i7-8850H "Coffee Lake" (2018 15" MacBook Pro)
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> **All numbers are in millions of integers per second.**
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u8` | **554.81** | **283.26** | 131.71 | 116.59 | 131.42 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u32` | **482.95** | **332.11** | 191.37 | 120.16 | 196.05 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u64` | **330.86** | **277.65** | 82.315 | 80.328 | 97.585 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u8` | 658.52 | 644.36 | 896.32 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u64` | **303.72** | 72.660 | 78.153 | 46.456 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> ### AMD Ryzen 5 2600X @ 4.125 GHz "Zen+"
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u32` | **293.88** | **235.92** | 160.48 | 159.13 | 150.05 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> | `u8` | 943.75 | 808.45 | 1,106.50 |
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> Ensure the Rust compiler has an appropriate `target-cpu` setting.
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> Your project will not compile unless this is set correctly.
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

> This crate uses *a lot* of unsafe code.
>
> — [github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4…](https://github.com/as-com/varint-simd/blob/0952d92bd547da51d189b9b34ee88ff4474db8b6/README.md)

</details>
