# atoi_radix10 (SWAR base-10 integer parsing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A 2021 SWAR integer parser that claims about a third faster than std for u16-u64 and many times faster for u128, with no published measurements.

| | |
|---|---|
| **Beats** | std's str::parse / from_str for integers, as of 2021 |
| **Claimed result** | u128 and i128: any number in under 25ns (maybe all under 15ns-20ns with avx on a targeted CPU), 'many many times faster than std'; u16, u32, u64: around 1/3 faster than std; u8/i8: about the same as std. |
| **Workload** | Parsing decimal integers of each width from byte slices |
| **Metric** | latency (ns per parse) |
| **Toolchain** | Nightly with the nightly and simd features for the best figures (MSRV 1.55) |
| **Measured** | 2021-05 |
| **Last commit** | 2026-08-17 |
| **Platforms** | Any (no_std); the simd feature uses x86 SSE/AVX |
| **Install** | cargo add atoi_radix10 |
| **Links** | [repository](https://github.com/gilescope/atoi_radix10) · [documentation](https://docs.rs/atoi_radix10) · [benchmark](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md) |

## Verdict

The README offers only rounded prose (u128 in under 25 ns, about a third faster than std for u16-u64, parity for u8) with no table, CPU, toolchain or results file, from a 0.0.1 release in June 2021 whose fastest paths need nightly features. Nothing newer re-measures it against std; see the atoi-simd entry for a current std comparison.

**Why tier D:** First-party prose with rounded figures; benches exist in the repository but no results, hardware or toolchain are published.

## Use it when

- You parse many u128/i128 values, where the claimed gap over std is largest

## Skip it when

- u8/i8 parsing, where it claims no gain
- You need a maintained, audited parser: it is a 0.0.1 crate whose author advises caution in production

## How it is fast

SWAR (SIMD within a register): several ASCII digits are loaded into one integer and combined with multiply-and-shift steps instead of a per-digit loop, with likely/unlikely hints and a fast path for single digits.

## What it costs

- unsafe code and more code size than std's parser

## Problems with the evidence

- No benchmark results, CPU or toolchain are published
- The figures are from 2021 and have not been re-measured against current std
- The fastest figures assume nightly features and a CPU-specific build

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> If you have to parse u128 and i128 numbers this crate does any number in under 25ns (and if you target a specific cpu with avx then maybe all under 15ns-20ns). It is hands down many many times faster than std rust (especially i128) across all the numbers.
>
> — [github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f…](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md)

> For u8/i8 it's about the same as std.  For u16, u32, u64 it's around 1/3 faster than std.
>
> — [github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f…](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md)

> `nightly` and `simd` features for highest speed (and target your specific cpu).
>
> — [github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f…](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md)

> Should I use this in production? As it's a new crate I would treat it with caution,
>
> — [github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f…](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md)

> Minimum rust version: 1.55
>
> — [github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f…](https://github.com/gilescope/atoi_radix10/blob/c13f16abf81acd3fd6e98ecfbb4f98bab32dfb1e/README.md)

</details>
