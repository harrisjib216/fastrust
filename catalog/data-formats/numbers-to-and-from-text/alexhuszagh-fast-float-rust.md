# fast-float2 (maintained fork of fast-float)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · ⚪ finished

> Patched fork of fast-float: 1.02x-1.35x faster than std's float parsing on typical data and slower on big integer-valued floats; worth it for its byte-slice and partial-parse API, not for speed.

| | |
|---|---|
| **Beats** | std's str::parse::<f64> (FromStr) |
| **Claimed result** | ns per f64, fast-float2 vs from_str. i7-14700K, Rust 1.81: canada 9.98 vs 11.59, mesh 5.56 vs 5.92, uniform 10.08 vs 11.23, iei 14.52 vs 14.75, but bi 56.19 vs 35.92. EPYC 7763 Linux, Rust 1.83: canada 19.83 vs 22.90, mesh 10.42 vs 12.72, bi 80.03 vs 62.20. EPYC 7763 Windows, Rust 1.83: canada 20.92 vs 25.93, mesh 10.02 vs 13.49, bi 94.37 vs 78.82. Range 1.02x-1.35x faster, 1.20x-1.56x slower on bi (ratios derived from page data). |
| **Workload** | Parsing f64 from text: canada.txt and mesh.txt coordinates, uniform random [0,1), large integer-valued floats (bi), %de%d integers (iei), reciprocals of random 32-bit integers (rec32); median of best timings, ns per value. |
| **Metric** | latency |
| **Hardware** | Intel i7-14700K; AMD EPYC 7763 (GitHub Actions) |
| **OS** | Ubuntu 24.04 (WSL2); Ubuntu 24.04.1; Windows Server 2022 |
| **Toolchain** | Rust 1.81 (i7-14700K); Rust 1.83 (EPYC 7763) |
| **Measured** | 2024-12-11 |
| **Last commit** | 2026-08-13 |
| **Platforms** | portable; no_std without the std feature; rustc 1.37+ |
| **Install** | cargo add fast-float2 |
| **Links** | [repository](https://github.com/Alexhuszagh/fast-float-rust) · [documentation](https://docs.rs/fast-float2) · [benchmark](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md) |

## Verdict

The README says the parser beats existing parsers by a large margin, but its own December 2024 tables put it only 1.02x-1.35x ahead of std's from_str on five datasets, and 1.20x-1.56x behind on large integer-valued floats. std adopted the same Eisel-Lemire algorithm in Rust 1.55, and the README itself tells users to use FromStr unless they need byte-slice or partial parsing.

**Why tier A:** Public benchmark tool in the repository (extras/simple-bench) with CPU, OS and Rust version stated per table; written by the crate's maintainer, who also wrote std's implementation.

## Use it when

- Parsing floats straight from &[u8] without UTF-8 validation
- You need parse_partial to read a float off the front of a larger buffer, for example in a hand-written tokenizer
- You are migrating off the unmaintained fast-float crate

## Skip it when

- Ordinary f64/f32 parsing from &str: the README itself recommends FromStr
- Inputs dominated by large integer-valued floats, where std was faster in every table

## How it is fast

A port of Daniel Lemire's fast_float (Eisel-Lemire): inputs with up to 19 significant digits are converted with one or two 64x64-bit multiplications against a power-of-five table, eight digits are parsed at a time with SWAR on little-endian targets, and longer inputs fall back to a big-decimal slow path. std's dec2flt has used the same algorithm since Rust 1.55.

## What it costs

- Extra dependency for, at most, about a third less time per float

## Problems with the evidence

- Tables were committed in December 2024 on Rust 1.81 and 1.83; std's parser has not changed algorithm since, but newer toolchains were not measured
- The table labelled Apple M1 (macOS) lists an AMD EPYC 7763 CPU, so it is not used here
- First-party numbers; the maintainer also wrote std's Eisel-Lemire port
- Patched in 0.2.2 for RUSTSEC-2025-0002 (segfault on empty input); use 0.2.2 or later

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> The presented parser seems to beat all of the existing C/C++/Rust float parsers known to us at the moment by a large margin
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> This implementation has been adopted by the Rust standard library: if you do not need parsing directly from bytes and/or partial parsers, you should use [FromStr](https://doc.rust-lang.org/std/str/trait.FromStr.html) for [f32](https://doc.rust-lang.org/std/primitive.f32.html) or [f64](https://doc.rust-lang.org/std/primitive.f64.html) instead.
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> - CPU: Intel i7-14700K 3.40GHz - OS: Ubuntu 24.04 (WSL2) - Rust: 1.81
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | fast-float2            | 9.98     | 5.56     | 10.08     | 56.19  | 14.52  | 15.09   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | from_str               | 11.59    | 5.92     | 11.23     | 35.92  | 14.75  | 16.76   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> - CPU: AMD EPYC 7763 64-Core Processor 3.20GHz - OS: Ubuntu 24.04.1 - Rust: 1.83
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | fast-float2            | 19.83    | 10.42    | 18.64     | 80.03  | 26.12  | 27.70   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | from_str               | 22.90    | 12.72    | 22.10     | 62.20  | 27.51  | 30.80   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> - OS: Windows Server 2022 (10.0.20348) - Rust: 1.83
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | fast-float2            | 20.92    | 10.02    | 19.34     | 94.37  | 27.09  | 30.84   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> | from_str               | 25.93    | 13.49    | 23.36     | 78.82  | 27.80  | 35.58   |
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> ### Apple M1 (macOS) - CPU: AMD EPYC 7763 64-Core Processor 3.20GHz
>
> — [github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c66…](https://github.com/Alexhuszagh/fast-float-rust/blob/dece2b139e3321995256c667c4fc429f6f66d50b/README.md)

> patched = [">=0.2.2"]
>
> — [github.com/rustsec/advisory-db/blob/35cac1c5054654c38bccc4e77818412…](https://github.com/rustsec/advisory-db/blob/35cac1c5054654c38bccc4e77818412dd03f1f3d/crates/fast-float2/RUSTSEC-2025-0002.md)

</details>
