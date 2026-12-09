# vb64

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Portable-SIMD base64 codec; 2x to 2.5x faster decoding than base64 on Zen 2 with AVX2, even with SSSE3 only; nightly-only and unmaintained.

| | |
|---|---|
| **Beats** | The base64 crate (0.21.5, its default scalar engine) |
| **Claimed result** | Zen 2 with AVX2: decoding 2x to 2.5x faster than base64, encoding around 1.2x to 1.5x faster; with only SSSE3, decoding even and encoding much worse. Blog: 'performance is 2x that of the baseline pretty much everywhere' for decoding |
| **Workload** | Criterion benchmark decoding and encoding messages of every length from 0 to a few hundred bytes, against base64 0.21.5 from crates.io. |
| **Metric** | time per encode/decode call (lower is better) |
| **Hardware** | AMD Zen 2 (exact model not stated), AVX2 |
| **Toolchain** | Rust nightly (std::simd), -Ctarget-cpu=native, -Zbuild-std |
| **Measured** | 2023-11 |
| **Last commit** | 2023-11-26 |
| **Platforms** | Nightly Rust only; SIMD gains measured on x86-64 with AVX2 |
| **Install** | cargo add vb64 (requires a nightly toolchain) |
| **Links** | [repository](https://github.com/mcy/vb64) · [documentation](https://docs.rs/vb64) · [benchmark](https://mcyoung.xyz/2023/11/27/simd-base64/) |

## Verdict

The README claims decoding 2x to 2.5x and encoding around 1.2x to 1.5x faster than base64, but only on a Zen 2 machine built with AVX2, -Ctarget-cpu=native and -Zbuild-std on nightly; the same README says that with only SSSE3 decoding is merely even with base64 and encoding is much worse. The numbers are read off a chart of short messages (0 to a few hundred bytes), the crate needs nightly std::simd, and it has had no commits since November 2023.

**Why tier C:** First-party: the criterion benchmark and compile flags are in the repository and the CPU family is named, but results are only a chart plus summary ratios, with no exact CPU model, compiler date or raw data.

## Use it when

- You already build on nightly with AVX2 targets and base64 decoding of short strings shows up in profiles

## Skip it when

- You need stable Rust: vb64 requires nightly std::simd
- Your targets lack AVX2; with only SSSE3 the author reports no decoding gain and slower encoding
- You want a maintained SIMD codec; base64-simd covers the same ground on stable

## How it is fast

Written against std::simd: it decodes a whole vector of ASCII at once, mapping characters to sextets with a perfect hash ((byte >> 4) minus a fix-up for '/') and a shuffle-based lookup instead of per-byte tables or range compares, checks validity across the vector, and loads the tail with one vector-sized load rather than a scalar loop, so short messages avoid branches.

## What it costs

- Best results need -Ctarget-cpu=native and -Zbuild-std, which makes binaries non-portable and builds slower

## Problems with the evidence

- Compared against base64 0.21.5's scalar engine as of November 2023; base64 has had releases since and was not re-measured
- Results are given as a chart and rounded ratios for one Zen 2 machine
- The author notes base64 decoding is rarely the bottleneck unless parsing base64 blobs embedded in JSON

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> On a Zen 2 machine and compiling with AVX2 support, decoding is between 2x to 2.5x faster than `base64`, while encoding is around 1.2x to 1.5x faster; with only SSSE3, decoding performance is even with `base64` and encoding is much worse.
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/R…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/README.md)

> To get maximum performance, compile with `-Ctarget-cpu=native` and `-Zbuild-std`, which will ensure ideal instruction selection.
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/R…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/README.md)

> Also this crate uses `std::simd` so it requires nightly.
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/R…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/README.md)

> unless you're parsing base64 blobs embedded in JSON
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/R…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/README.md)

> base64 = "0.21.5"
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/C…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/Cargo.toml)

> channel = "nightly"
>
> — [github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/r…](https://github.com/mcy/vb64/blob/4054dd22b07c9443b97942d2bb6ed30a6b5c67e8/rust-toolchain.toml)

> I wrote a benchmark that decodes messages of every length from 0 to something like 200 or 500 bytes, and compared it against the baseline base64 implementation on crates.io.
>
> — [mcyoung.xyz/2023/11/27/simd-base64/](https://mcyoung.xyz/2023/11/27/simd-base64/)

> The variance is super tight, and our performance is 2x that of the baseline pretty much everywhere.
>
> — [mcyoung.xyz/2023/11/27/simd-base64/](https://mcyoung.xyz/2023/11/27/simd-base64/)

> the Zen 2 in the machine I'm writing this with
>
> — [mcyoung.xyz/2023/11/27/simd-base64/](https://mcyoung.xyz/2023/11/27/simd-base64/)

> if we subtract one if byte == b'/' , we have a perfect hash for the ranges.
>
> — [mcyoung.xyz/2023/11/27/simd-base64/](https://mcyoung.xyz/2023/11/27/simd-base64/)

> splitting into two parts lets us call Simd::from_slice() , which performs a single, vector-sized load.
>
> — [mcyoung.xyz/2023/11/27/simd-base64/](https://mcyoung.xyz/2023/11/27/simd-base64/)

</details>
