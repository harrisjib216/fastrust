# reed-solomon-simd (O(n log n) Reed-Solomon erasure coding, Leopard-RS algorithm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Erasure coding (Reed-Solomon)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT AND BSD-3-Clause` · 🟢 active

> O(n log n) Reed-Solomon erasure coding over GF(2^16); claims to beat reed-solomon-erasure and three others except small decodes, with no rival numbers shown.

| | |
|---|---|
| **Beats** | reed-solomon-erasure (the most used Rust Reed-Solomon crate), with reed-solomon-16, reed-solomon-novelpoly and leopard-codec in the comparison example |
| **Claimed result** | README: "This crate is the fastest in all cases on my AMD Ryzen 5 3600, except in the case of decoding with about 42 or fewer recovery shards." Own throughput, single core AVX2, 1024-byte shards: 32:32 encode 10.237 GiB/s, decode 254.24 MiB/s (1% loss); 1024:1024 encode 4.8495 GiB/s, decode 1.3017 GiB/s; 32 768 : 32 768 encode 1.6049 GiB/s, decode 681.39 MiB/s. No figures for the other crates. |
| **Workload** | Encode (add all original shards, then encode) and decode (minimum shards supplied, 1% or 100% of originals lost) for original:recovery counts from 32:32 to 32768:32768, 1024-byte shards; throughput over original plus recovery bytes. |
| **Metric** | throughput (GiB/s, MiB/s) |
| **Hardware** | AMD Ryzen 5 3600 (Zen 2), single core, AVX2; Apple M1 said to be within 10% |
| **Toolchain** | cargo bench (criterion); rustc version not stated |
| **Measured** | 2024-02 |
| **Last commit** | 2025-10-14 |
| **Platforms** | x86/x86_64 (SSSE3, AVX2) and AArch64 (Neon) with runtime detection; portable Rust fallback; no_std |
| **Install** | cargo add reed-solomon-simd |
| **Links** | [repository](https://github.com/AndersTrier/reed-solomon-simd) · [documentation](https://docs.rs/reed-solomon-simd) · [benchmark](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md) |

## Verdict

The README publishes only its own throughput (10.2 GiB/s encode at 32:32 shards down to 1.6 GiB/s at 32768:32768 on one Zen 2 core) and says in prose that it is the fastest of five crates in all cases except decoding with about 42 or fewer recovery shards. No numbers for reed-solomon-erasure or the others are given, so the comparison is a statement, not a measurement on the page; the comparison program is in the repository for anyone to run.

**Why tier D:** First-party and directional: the cross-crate result is one sentence with no figures. The self-throughput table states the CPU and shard size but no toolchain.

## Use it when

- You need many shards (hundreds to tens of thousands), where an O(n log n) code pulls away from matrix-based ones
- You want erasure coding in pure Rust with runtime SIMD selection on x86 and AArch64

## Skip it when

- You decode with only a few dozen recovery shards, the case the author says it does not win
- You need error detection inside shards: it only recovers erasures, so add a checksum per shard

## How it is fast

It implements the Leopard-RS construction: shards are encoded and decoded with additive FFTs over GF(2^16), so the cost grows as n log n in the shard count instead of the n squared matrix multiplication of Vandermonde/Cauchy codes such as reed-solomon-erasure. The field multiplications run through SSSE3, AVX2 or Neon table lookups chosen at run time.

## What it costs

- Not wire-compatible with Vandermonde-matrix Reed-Solomon implementations
- Up to 32768 original plus 32768 recovery shards (more with restrictions); per-instance work buffers

## Problems with the evidence

- The comparison with other crates is prose only; run `cargo run --release --example quick-comparison` to get figures
- One-time table initialisation of under 10 ms can dominate tiny workloads, as the README notes
- Table measured in February 2024 on a 2019 CPU; no rustc version
- Shard sizes must be even; codes are not compatible with reed-solomon-erasure output
- The only outside figures come from a competitor: the README of reed-solomon-engine (a matrix-based Reed-Solomon crate, July 2026, Apple M1 Pro, 1200-byte shards, reed-solomon-simd 3.1.0) measured reed-solomon-simd encoding faster than its own matrix engine from 16+8 shards up (58.2 against 372 microseconds at 128+128) but paying a roughly 152 microsecond decode floor that made it far slower on small codes (152.4 against 0.158 microseconds at 4+2), which matches the README's exception for decoding with few recovery shards; reed-solomon-erasure itself was not in that run.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> This crate is the fastest in all cases on my AMD Ryzen 5 3600, except in the case of decoding with about 42 or fewer recovery shards.
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> to run few simple benchmarks against [`reed-solomon-16`], [`reed-solomon-erasure`], [`reed-solomon-novelpoly`] and [`leopard-codec`] crates.
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> | 32: 32              | 10.237 GiB/s | 254.24 MiB/s ; 253.60 MiB/s |
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> | 1024 : 1024         | 4.8495 GiB/s | 1.3017 GiB/s ; 1.4178 GiB/s |
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> | 32 768 : 32 768     | 1.6049 GiB/s | 681.39 MiB/s ; 667.93 MiB/s |
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> - Single core AVX2 on an AMD Ryzen 5 3600 (Zen 2, 2019). - On an Apple Silicon M1 CPU throughput is about the same (+-10%).
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> - Shards are 1024 bytes.
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> There's also a one-time initialization (< 10 ms) for computing tables which can dominate at really small data amounts.
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> Reed-Solomon erasure coding based on [Leopard-RS], featuring:  - `O(n log n)` complexity.
>
> — [github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e…](https://github.com/AndersTrier/reed-solomon-simd/blob/df1b4fee7f28e2ea9b02e05169b7b93150fdf932/README.md)

> Measured on an Apple M1 Pro (aarch64, NEON kernel), 1200-byte shards, release profile, codec objects reused, median of batched samples. Microseconds per operation, lower is better.
>
> — [github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881…](https://github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881386527ac1844e25c6dc1af/README.md)

> | 4+2, 1 lost | **0.158** | 152.4 |
>
> — [github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881…](https://github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881386527ac1844e25c6dc1af/README.md)

> | 16+8 | 2.78 | **2.39** | | 32+16 | 10.9 | **6.23** | | 64+16 | 21.6 | **11.8** | | 64+64 | 86.9 | **23.1** | | 128+128 | 372 | **58.2** |
>
> — [github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881…](https://github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881386527ac1844e25c6dc1af/README.md)

> `reed-solomon-simd` pays a ~152 microsecond floor that does not scale down with shard count or erasure count.
>
> — [github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881…](https://github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881386527ac1844e25c6dc1af/README.md)

> name = "reed-solomon-simd" version = "3.1.0"
>
> — [github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881…](https://github.com/stephenberry/reed-solomon-engine/blob/656761fdaf64a49881386527ac1844e25c6dc1af/Cargo.lock)

</details>
