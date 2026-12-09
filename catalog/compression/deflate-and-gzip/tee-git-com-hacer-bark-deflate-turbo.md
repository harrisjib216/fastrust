# deflate-turbo (safe-Rust DEFLATE/zlib/gzip with libdeflate's algorithms)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `0BSD OR Apache-2.0` · 🟢 active

> Safe-Rust port of libdeflate's algorithms: 2.6x miniz_oxide's compression speed at level 6 and 1.7x its decoding.

| | |
|---|---|
| **Beats** | flate2's default backend miniz_oxide; also zlib-rs, zune-inflate and libdeflate (C) |
| **Claimed result** | MiB/s on Silesia (one core): level 6 57 vs miniz_oxide 22 and zlib-rs 48; level 9 37 vs miniz_oxide 17; level 1 122 vs zlib-rs 130; decode 489 vs miniz_oxide 281, zlib-rs 364, libdeflate 663 |
| **Workload** | Compress dickens, ooffice, xml and x-ray from the Silesia corpus at levels 1, 6, 9 and 12, and decode libdeflate's level-6 stream. |
| **Metric** | throughput (MiB/s, one core) and compressed size |
| **Measured** | 2026 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; no_std with alloc |
| **Install** | cargo add deflate-turbo |
| **Links** | [repository](https://tee-git.com/hacer-bark/deflate-turbo) · [documentation](https://docs.rs/deflate-turbo) · [benchmark](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md) |

## Verdict

On four Silesia files it compressed at 57 MiB/s at level 6 against 22 MiB/s for miniz_oxide (2.6x) with slightly smaller output, 37 against 17 MiB/s at level 9, and decoded at 489 against 281 MiB/s (1.7x, both derived from page data). It also beats zlib-rs everywhere except level 1, where zlib-rs is faster but its output 14 points larger; libdeflate in C is still 1.36x faster at decoding (derived).

**Why tier C:** First-party; the Criterion benchmarks and reproduction steps are in the repository, but no CPU, OS or compiler is stated.

## Use it when

- Whole-buffer gzip/zlib compression or decompression in safe Rust where miniz_oxide is the bottleneck

## Skip it when

- Level-1 speed matters more than size: zlib-rs is a little faster there
- You can link C: libdeflate is still faster at levels 1-6 and decoding

## How it is fast

libdeflate's match finders and parameters (including near-optimal parsing at levels 10-12), with hot loops that run only while a fixed margin of input and output remains so bounds checks stay cheap, and SIMD CRC-32 from crc-turbo-rs.

## What it costs

- Bounds checks cost about 1.4x libdeflate's instructions at levels 1-9, per the README

## Problems with the evidence

- No hardware or compiler stated
- Four Silesia files only
- Crate first published November 2026

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Decoding is faster than `zlib-rs`, `miniz_oxide` and `zune-inflate`, at about 75% of libdeflate's speed.
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> `cargo bench` ([criterion.rs](https://github.com/bheisler/criterion.rs)), one core, on `dickens`, `ooffice`, `xml` and `x-ray` from the
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | **deflate-turbo** | Rust | none | 122 (**48.7%**) | 57 (**45.1%**) | **37** (**44.8%**) | **6.2** (**43.3%**) | 489 |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [libdeflate](https://github.com/ebiggers/libdeflate) | C | — | **138** (**48.7%**) | **61** (**45.1%**) | 35 (**44.8%**) | 6.1 (**43.3%**) | **663** |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [zlib-rs](https://crates.io/crates/zlib-rs) | Rust | yes | 130 (62.9%) | 48 (46.6%) | 26 (44.9%) | — | 364 |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> | [miniz_oxide](https://crates.io/crates/miniz_oxide) | Rust | none | 115 (55.0%) | 22 (45.2%) | 17 (45.1%) | — | 281 |
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

> `zlib-rs` is faster at level 1, but its output is 14 points larger.
>
> — [tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce…](https://tee-git.com/hacer-bark/deflate-turbo/raw/commit/67310f202c39b7442ce63332f9450a360feacb1d/README.md)

</details>
