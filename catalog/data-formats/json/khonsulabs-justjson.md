# justjson

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Borrowing JSON Value parser without serde; 1.1x-1.4x faster than serde_json::Value on one small document in 2023.

| | |
|---|---|
| **Beats** | serde_json 1.0 parsing into serde_json::Value (simd-json and json-deserializer also timed) |
| **Claimed result** | Small JSON payload, compact: justjson Value from str 739.94 ns, Document 618.64 ns, serde-json 833.17 ns, simd-json (bytes) 691.48 ns. Pretty-printed: justjson 804.91 ns, Document 607.13 ns, serde-json 862.12 ns, simd-json 704.71 ns. justjson is 1.07x to 1.42x faster than serde_json (derived from page data) |
| **Workload** | Parse one small JSON document, compact and pretty-printed, into a dynamic value |
| **Metric** | time per parse (Criterion median) |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native" |
| **Measured** | 2023-01 |
| **Last commit** | 2023-12-08 |
| **Platforms** | Any Rust target; no_std, with a heapless Document variant |
| **Install** | cargo add justjson |
| **Links** | [repository](https://github.com/khonsulabs/justjson) · [documentation](https://docs.rs/justjson) · [benchmark](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md) |

## Verdict

On its single small-payload benchmark, parsing into justjson's Value took 739.94 ns against serde_json's 833.17 ns (1.13x) and its single-allocation Document 618.64 ns (1.35x); simd-json was about as fast. The numbers are from January 2023, on one tiny document, with no hardware stated, and the crate has had no commits since December 2023 (derived from page data).

**Why tier C:** First-party Criterion output with public bench code and the RUSTFLAGS stated, but no hardware, a single small input, and nearly four years old.

## Use it when

- You need a dynamic JSON value without serde, or in no_std or heapless environments

## Skip it when

- You deserialize into typed structs; serde_json with derive is the normal path
- You need an actively maintained crate

## How it is fast

Strings and numbers borrow from the input instead of being decoded and allocated up front, and the Document type stores the whole tree in a single Vec, cutting allocations per object and array.

## What it costs

- Values borrow from the input buffer
- The faster Document API must be walked by iteration

## Problems with the evidence

- One small benchmark document only
- January 2023 numbers with no hardware stated
- Not maintained since 2023

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> There currently is only a single benchmark, testing a small JSON payload in both pretty and compact representations.
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> You can run the benchmarks by executing `RUSTFLAGS="-C target-cpu=native" cargo bench -p benchmarks --all-features`.
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small-pretty/justjson/str                         time:   [802.34 ns 804.91 ns 807.35 ns] small-pretty/justjson/doc/str                         time:   [603.15 ns 607.13 ns 611.21 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small-pretty/serde-json/str                         time:   [860.82 ns 862.12 ns 863.43 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small-pretty/simd-json/bytes                         time:   [702.67 ns 704.71 ns 706.61 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small/justjson/str      time:   [736.80 ns 739.94 ns 743.56 ns] small/justjson/doc/str  time:   [611.54 ns 618.64 ns 625.15 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small/serde-json/str    time:   [831.89 ns 833.17 ns 834.69 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

> small/simd-json/bytes   time:   [690.41 ns 691.48 ns 692.79 ns]
>
> — [github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8…](https://github.com/khonsulabs/justjson/blob/56a65678e3980698f49d12bbefae3d8c9a5dd721/README.md)

</details>
