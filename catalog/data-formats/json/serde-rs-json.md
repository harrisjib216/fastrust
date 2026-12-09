# serde_json (against RapidJSON)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust's default JSON library; its README's 'competitive with C/C++ or 30% faster' holds for typed-struct parsing against RapidJSON's DOM, not DOM to DOM.

| | |
|---|---|
| **Beats** | RapidJSON (C++), built with gcc 10.1 and clang 11 on the same machine; also rustc-serialize 0.3.24, Rust's JSON default before serde |
| **Claimed result** | README: 500 to 1000 MB/s deserialization, 600 to 900 MB/s serialization, 'competitive with the fastest C and C++ JSON libraries or even 30% faster'. json-benchmark on an i7-6600U, MB/s, serde_json DOM / struct vs RapidJSON gcc: parse canada 320 / 580 vs 390, citm_catalog 420 / 710 vs 890, twitter 300 / 550 vs 440; stringify canada 430 / 310 vs 250, citm_catalog 560 / 880 vs 1650, twitter 910 / 1060 vs 870. rustc-serialize struct parse: 120, 140 and 87 MB/s, so serde_json is 4.8x, 5.1x and 6.3x faster (derived from page data) |
| **Workload** | nativejson-benchmark's canada.json, citm_catalog.json and twitter.json, parsed into a DOM or typed structs and serialized back, in memory |
| **Metric** | throughput (MB/s), best of two runs |
| **Hardware** | Intel Core i7-6600U @ 2.60GHz (2015 laptop CPU) |
| **OS** | Ubuntu 18.04 (C++ compilers); Rust run OS not stated |
| **Toolchain** | rustc 1.59.0-nightly (2021-12-07), -C target-cpu=native, serde_json 1.0.72; RapidJSON with gcc 10.1.0 and clang 11.0.0 |
| **Measured** | 2021-12-07 |
| **Last commit** | 2026-12-06 |
| **Platforms** | All Rust targets (no_std with alloc) |
| **Install** | cargo add serde_json |
| **Links** | [repository](https://github.com/serde-rs/json) · [documentation](https://docs.rs/serde_json) · [benchmark](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md) |

## Verdict

The README says serde_json is competitive with the fastest C and C++ JSON libraries 'or even 30% faster for many use cases'. In serde's own json-benchmark, the gains over RapidJSON (gcc) come from parsing into typed structs (canada 580 vs 390 MB/s, twitter 550 vs 440) and some serialization; parsing into a DOM, the like-for-like comparison with RapidJSON's DOM, serde_json is slower on all three files (320 vs 390, 420 vs 890, 300 vs 440 MB/s), and citm_catalog stringify is 880 vs 1650 MB/s. Its DOM parse rates also fall below the README's '500 to 1000' MB/s. Against rustc-serialize, the default it replaced, it is about 5-6x faster.

**Why tier A:** Public benchmark code for both the Rust and C++ sides, with CPU, rustc nightly, target-cpu flag and C++ compiler versions stated; first-party (serde maintainers), and the Rust and C++ numbers were taken 18 months apart.

## Use it when

- You parse JSON into known Rust types: struct parsing is where it matches or beats RapidJSON.
- You need the standard, widely supported JSON crate for serde.

## Skip it when

- You parse into an untyped DOM on hot paths: simd-json and sonic-rs are faster there.
- Throughput on large documents dominates and a SIMD parser is acceptable.

## How it is fast

With serde derive, parsing goes straight from bytes into the target struct's fields without an intermediate tree, and serialization writes fields directly; string handling borrows from the input where possible. The DOM path (serde_json::Value) allocates a map or vector per container and is the slower mode.

## What it costs

- Typed parsing requires defining or deriving Deserialize for the data's shape.

## Problems with the evidence

- RapidJSON numbers date from June 2020 and the Rust numbers from December 2021, on the same laptop.
- The 30% claim compares serde_json's typed parsing with RapidJSON's DOM parsing; they do different work.
- First-party benchmark; best of two runs per number.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It is fast. You should expect in the ballpark of 500 to 1000 megabytes per second deserialization and 600 to 900 megabytes per second serialization, depending on the characteristics of your data. This is competitive with the fastest C and C++ JSON libraries or even 30% faster for many use cases.
>
> — [github.com/serde-rs/json/blob/fb0e0849a5f39efdf2847519d762fd130ec9f…](https://github.com/serde-rs/json/blob/fb0e0849a5f39efdf2847519d762fd130ec9f290/README.md)

> ======= serde_json ======= parse|stringify ===== parse|stringify ==== data/canada.json         320 MB/s   430 MB/s   580 MB/s   310 MB/s data/citm_catalog.json   420 MB/s   560 MB/s   710 MB/s   880 MB/s data/twitter.json        300 MB/s   910 MB/s   550 MB/s  1060 MB/s
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> ==== rustc_serialize ===== parse|stringify ===== parse|stringify ==== data/canada.json         150 MB/s    67 MB/s   120 MB/s    46 MB/s data/citm_catalog.json   210 MB/s   180 MB/s   140 MB/s   210 MB/s data/twitter.json        120 MB/s   330 MB/s    87 MB/s   350 MB/s
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> ===== rapidjson-gcc ====================== parse|stringify ==== data/canada.json                         390 MB/s   250 MB/s data/citm_catalog.json                   890 MB/s  1650 MB/s data/twitter.json                        440 MB/s   870 MB/s
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> - Intel(R) Core(TM) i7-6600U CPU @ 2.60GHz *(laptop CPU from 2015)* - rustc 1.59.0-nightly (0b6f079e4 2021-12-07)
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> - gcc version 10.1.0 (Ubuntu 10.1.0-2ubuntu1~18.04)
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> - [serde\_json] 1.0.72 - [rustc-serialize] 0.3.24
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/README.md)

> rustflags = ["-C", "target-cpu=native"]
>
> — [github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e84707…](https://github.com/serde-rs/json-benchmark/blob/17b13dd2d7a5e5fdd5594e847077932f955b5e2b/.cargo/config.toml)

</details>
