# libflate (pure-Rust DEFLATE, zlib and gzip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> A pure-Rust DEFLATE/zlib/gzip implementation whose own benchmark has it decoding 1.41x slower than flate2 and encoding faster only by compressing less; not a speed upgrade.

| | |
|---|---|
| **Beats** | flate2 at Compression::default() (in 2017 backed by the C miniz library; today by miniz_oxide), and the inflate crate |
| **Claimed result** | enwiki-latest-all-titles-in-ns0 (265M): encode libflate elapsed=8.137013s, size=83259010 vs flate2 elapsed=9.814607s, size=74692153; decode libflate elapsed=1.354556s vs flate2 elapsed=0.960907s vs inflate elapsed=1.926142s. libflate encodes 1.21x faster with 11% larger output and decodes 1.41x slower than flate2 (derived from page data). |
| **Workload** | Compressing and decompressing the 265 MB English Wikipedia all-titles dump as raw DEFLATE, single pass, wall-clock time. |
| **Metric** | time; compressed size |
| **Toolchain** | cargo run --release; flate2, inflate at "*" (2017 versions); rustc not stated |
| **Measured** | 2017-12 |
| **Last commit** | 2026-09-06 |
| **Platforms** | Any target; pure Rust |
| **Install** | cargo add libflate |
| **Links** | [repository](https://github.com/sile/libflate) · [documentation](https://docs.rs/libflate) · [benchmark](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/README.md) |

## Verdict

Its own informal benchmark does not show it beating the default. Encoding was 17% faster than flate2 but produced 11% larger output (83.3 MB vs 74.7 MB), so it was not doing the same work; decoding was 1.41x slower than flate2 and only beat the inflate crate. Those numbers are from 2017, and flate2's default backend has since moved to miniz_oxide, so nothing newer supports choosing libflate for speed.

**Why tier B:** The project's own figures are a 2017 informal run with no hardware or toolchain; an independent 2026 benchmark by a competing crate's maintainers, with versions, machine and build settings stated, re-measured libflate against flate2's backends on the same compress and decompress tasks.

## Use it when

- You specifically want its non-blocking decoder API or its independent implementation, not speed

## Skip it when

- You want the fastest DEFLATE in Rust: flate2 (miniz_oxide, or zlib-rs/zlib-ng backends) decoded faster even in libflate's own benchmark

## How it is fast

It is not positioned as faster: it is an independent pure-Rust encoder and decoder (with a non-blocking decoder variant), whose default encoder trades compression ratio for speed relative to flate2's default level.

## What it costs

- Larger compressed output than flate2 at default settings

## Problems with the evidence

- The benchmark is from December 2017; flate2's default backend then was the C miniz library, not today's miniz_oxide, and neither side has been re-measured in the README
- Encoder comparison is at different compression ratios, so the encode times are not like-for-like
- An independent July 2026 benchmark by the makers of the competing zenflate (Ryzen 9 7950X, no target-cpu=native) measured libflate 2.3.0 against current crates: compressing 1 MB of mixed data took 28.81 ms at its only setting against 14.63 ms for miniz_oxide 0.9.1 at level 6, and decompressing took 4.06 ms against 1.81 ms, with libflate the slowest decoder on every Silesia file but one (34.85 ms on dickens against 18.48 ms for miniz_oxide); libflate is used through its io::Read/io::Write adapters, as the benchmark notes.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> An Informal Benchmark
>
> — [github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a8…](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/README.md)

> -rw-rw-r-- 1 foo foo 265M May 18 05:19 enwiki-latest-all-titles-in-ns0
>
> — [github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a8…](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/README.md)

> # ENCODE (input_size=277303937) - libflate: elapsed=8.137013s, size=83259010 -   flate2: elapsed=9.814607s, size=74692153
>
> — [github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a8…](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/README.md)

> # DECODE (input_size=74217004) - libflate: elapsed=1.354556s, size=277303937 -   flate2: elapsed=0.960907s, size=277303937 -  inflate: elapsed=1.926142s, size=277303937
>
> — [github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a8…](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/README.md)

> flate2::write::DeflateEncoder::new(BenchWriter::new(), flate2::Compression::default()),
>
> — [github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a8…](https://github.com/sile/libflate/blob/fd6cfb6b21328ee81ff95178aed45d64a94a86a3/flate_bench/src/main.rs)

> | [libflate](https://crates.io/crates/libflate) | 2.3.0 | Rust, compress + decompress (no level knob) |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | [miniz_oxide](https://crates.io/crates/miniz_oxide) | 0.9.1 | Rust, compress + decompress |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> - Date: 2026-07-13
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | miniz_oxide | 2.81 ms | 14.63 ms | 15.97 ms | 15.33 ms (L9) |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | libflate | — | 28.81 ms (single default setting) | — | — |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | miniz_oxide | 89.0 µs | 69.2 µs | 1.81 ms | 2.10 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | libflate | 110.6 µs | 179.8 µs | 4.06 ms | 5.09 ms |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> | dickens | 13.11 | 8.67 | 11.30 | 11.07 | 13.33 | 11.84 | 18.48 | 20.98 | 34.85 |
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

> Local WSL2 run (7950X)
>
> — [github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f…](https://github.com/imazen/zenflate/blob/39d71bffcdb3e8f395b6faf9e8f7b9e8b4f0797c/benchmarks/deflate_rust_ecosystem_2026-07-13.md)

</details>
