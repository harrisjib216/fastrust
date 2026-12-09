# simd-json5 (SIMD JSON5 parser and serializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD JSON5 parser: 1.5x to 2.9x the json5 crate, about serde_json speed on strict JSON.

| | |
|---|---|
| **Beats** | The json5 crate (the usual JSON5 parser) and serde-json5; serde_json for strict JSON |
| **Claimed result** | 1.5-2.9x faster than json5 and 8.7-43x faster than serde-json5 at parsing. Parse MB/s: twitter.json 669 vs json5 234, serde-json5 16, serde_json 466, sonic-rs 2192; json5.json5 278 vs json5 189; canada.json 327 vs serde_json 366. Serialize twitter.json 3318 vs json5 245 MB/s |
| **Workload** | Parse into a DOM and serialize back for twitter.json, citm_catalog.json, canada.json and a JSON5 document. |
| **Metric** | throughput (decimal MB/s) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target, SIMD where available |
| **Install** | cargo add simd-json5 |
| **Links** | [repository](https://github.com/lxl66566/simd-json5) · [documentation](https://docs.rs/simd-json5) · [benchmark](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md) |

## Verdict

Parsing JSON5 or JSON it ran at 278 to 826 MB/s against 189 to 335 MB/s for the json5 crate (1.5x to 2.9x) and 16 to 38 MB/s for serde-json5, and serialized 6x to 14x faster than json5 (derived from page data). On strict JSON it is roughly level with serde_json, slower on canada.json (327 against 366 MB/s), and well behind simd-json and sonic-rs.

**Why tier C:** First-party; benchmark scripts are in the repository, but no hardware, OS or compiler is stated.

## Use it when

- Config or data files in JSON5 (comments, trailing commas, unquoted keys) that you parse often or in bulk

## Skip it when

- Strict JSON: serde_json is as fast, and simd-json or sonic-rs are up to about 4.5x faster

## How it is fast

A SIMD pass indexes structural characters, including comments, unquoted keys and single-quoted strings, then a semantic pass builds a zero-copy Value borrowing from the input.

## Problems with the evidence

- No hardware or compiler stated
- AI-agent-assisted repository (AGENTS.md); crate first published October 2026

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> simd-json5 is the fastest JSON5 implementation on every corpus: 1.5-2.9x faster than `json5` and 8.7-43x faster than `serde-json5`. Against `serde_json` it parses up to 1.4x faster (behind on `canada.json`) and serializes on par (ahead on `twitter.json`); the SIMD specialists `simd-json` and `sonic-rs` stay ahead on most strict-JSON input (up to ~4.5x).
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | Corpus            | simd-json5 | json5 | serde-json5 | serde_json | simd-json | sonic-rs |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | twitter.json      |    **669** |   234 |          16 |        466 |       765 |     2192 |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | citm_catalog.json |    **826** |   335 |          31 |        637 |      1007 |     2416 |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | canada.json       |    **327** |   217 |          38 |        366 |       520 |     1477 |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | json5.json5       |    **278** |   189 |          30 |          - |         - |        - |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

> | twitter.json      |   **3318** |   245 |         234 |       2864 |
>
> — [github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eeb…](https://github.com/lxl66566/simd-json5/blob/b7496ba430e9094bfe5f951d7f74eebd4340d959/README.md)

</details>
