# naumi (binary serialization format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Compact binary serializer: 4-17x faster than serde_cbor and simd-json on one integer struct, never compared with bincode.

| | |
|---|---|
| **Beats** | serde_cbor, simd-json, pot and alkahest; bincode, the usual Rust default, is not in the comparison |
| **Claimed result** | 1M structs: encode 6,4 ms vs alkahest 24,3 ms, serde_cbor 40,8 ms, pot 72,64 ms, simd-json 107,6 ms; decode 6,8 ms vs 22,7 ms, 115,2 ms, 187,9 ms, 466,3 ms; size 15002002 bytes vs 31904769 (CBOR) |
| **Workload** | Encoding and decoding a 1,000 x 1,000 Vec<Vec<struct { u8, u16, u32, u64 }>> of random values |
| **Metric** | time per encode/decode (cargo bench); encoded size |
| **Toolchain** | nightly Rust (#[bench]); release profile with lto = true, codegen-units = 1, opt-level = 3 |
| **Last commit** | 2024-03-13 |
| **Platforms** | Any Rust target |
| **Install** | cargo add naumi |
| **Links** | [repository](https://github.com/Paradist/naumi) · [documentation](https://docs.rs/naumi) · [benchmark](https://github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d20c9/README.md) |

## Verdict

naumi encodes 1M four-integer structs in 6,4 ms and decodes in 6,8 ms, ahead of alkahest (24,3/22,7 ms), serde_cbor (40,8/115,2 ms), pot and simd-json. But the only data shape is a fixed-width struct of u8/u16/u32/u64, where naumi writes the raw 15 bytes per record, and the comparison leaves out bincode and postcard, the formats it would compete with; beating self-describing CBOR and JSON on this input says little.

**Why tier C:** First-party; the benchmark crate is public with its release profile (LTO, codegen-units 1), but it uses the nightly test harness and no machine or toolchain is stated.

## Use it when

- Experiments with compact, non-self-describing encodings between Rust programs you control

## Skip it when

- You need schema evolution, cross-language support or a maintained format: bincode or postcard are the usual choices

## How it is fast

Writes fields as raw little-endian bytes through its own derive macro (VarInt only for lengths), with no field names, tags or serde visitor layer.

## What it costs

- Non-self-describing; Rust-only

## Problems with the evidence

- No bincode or postcard comparison
- A single fixed-width struct shape
- Benchmarks ran on naumi 0.2; no hardware stated
- Not updated since March 2024

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | **Naumi** | 6,4 ms | 6,8 ms | 15002002 | | **Alkahest** | 24,3 ms | 22,7 ms | 15008008 | | **Pot** | 72,64 ms | 187,9 ms | 23994125 | | **Cbor** | 40,8 ms | 115,2 ms | 31904769 | | **SimdJson** | 107,6 ms | 466,3 ms | 62543210 |
>
> — [github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d…](https://github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d20c9/README.md)

> struct SomeData {     d1: u8,     d2: u16,     d3: u32,     d4: u64, }
>
> — [github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d…](https://github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d20c9/benchmarks/src/naumi_bench.rs)

> let rows = 1_000;     let columns = 1_000;
>
> — [github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d…](https://github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d20c9/benchmarks/src/naumi_bench.rs)

> serde_cbor = "0.11.2"
>
> — [github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d…](https://github.com/Paradist/naumi/blob/7f7cd575e09725715214d70ded82aef3640d20c9/benchmarks/Cargo.toml)

</details>
