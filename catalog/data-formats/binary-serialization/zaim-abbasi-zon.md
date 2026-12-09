# ZON (zon-lib zero-copy binary format, against JSON)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (with a WebAssembly/JavaScript package)` · `MIT` · 🔴 abandoned

> Hand-laid-out zero-copy binary buffer whose '6.2x faster than JSON' compares reading fixed offsets with parsing JSON text; no comparison with rkyv, FlatBuffers or Cap'n Proto.

| | |
|---|---|
| **Beats** | serde_json deserializing a three-field struct into an owned value |
| **Claimed result** | README: JSON ~117.43 ns vs ZON ~18.83 ns per access (6.2×). Committed Criterion output: json_deserialize 147.06 ns vs zon_access 21.973 ns |
| **Workload** | Reading id, score and name from one Player struct: serde_json::from_str into the struct versus ZonReader::new plus three offset reads on a pre-built buffer |
| **Metric** | mean time per access (Criterion) |
| **Hardware** | Unstated ('a consumer workstation') |
| **Toolchain** | serde_json via serde 1.0; Criterion 0.5 |
| **Last commit** | 2026-02-07 |
| **Platforms** | Rust and JavaScript via WebAssembly |
| **Install** | cargo add zon-lib |
| **Links** | [repository](https://github.com/zaim-abbasi/zon) · [documentation](https://docs.rs/zon-lib) · [benchmark](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/serialization_bench.rs) |

## Verdict

The '6.2x faster than JSON' figure compares serde_json fully deserializing a struct (parsing text and allocating a String) with ZON reading three u32s and a string slice at hand-computed offsets from a buffer that was laid out by hand. That is a comparison of parsing against not parsing: any zero-copy format (rkyv, FlatBuffers, Cap'n Proto) does the same, and none was measured. The committed Criterion output also shows different numbers (147 ns vs 22 ns, flagged as a regression) from the README's 117.43 ns vs 18.83 ns, with no hardware stated.

**Why tier C:** First-party; the Criterion bench and one raw output file are in the repository, but the README's numbers are from an unspecified 'consumer workstation' and the benchmark is a single 3-field struct.

## Use it when

- Probably never in place of an established zero-copy format; it is a single-release experiment

## Skip it when

- You want zero-copy reads: rkyv, FlatBuffers and Cap'n Proto are mature and benchmarked against each other
- You need self-describing interchange: it is not a JSON replacement

## How it is fast

It does not parse: the writer places fields at 64-byte-aligned offsets and the reader validates a header and reads integers and string slices in place. That is the standard zero-copy trade, without a schema or derive to generate the layout.

## What it costs

- No schema evolution, derive support or tooling

## Problems with the evidence

- The benchmark is one 3-field struct
- The ZON buffer is built by hand with manual padding and offsets
- README and committed Criterion numbers disagree
- One release and no activity since February 2026

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **A Zero-Copy, Schema-Less Binary Format**   **6.2× Faster than JSON**
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/README.md)

> <td align="right">~117.43 ns</td>
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/README.md)

> <td align="right"><b>~18.83 ns</b></td>
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/README.md)

> > *Benchmark conducted on a strictly aligned composite workload on a consumer workstation.*
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/README.md)

> let p: Player = serde_json::from_str(black_box(&json_str)).unwrap();
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/serialization_bench.rs)

> let id = reader.read_u32(root).unwrap();             let score = reader.read_u32(root + 4).unwrap();             let name_ptr = reader.read_u32(root + 8).unwrap();             let name = reader.read_string(name_ptr).unwrap();
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/serialization_bench.rs)

> // 2. pad to 64-byte alignment
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/serialization_bench.rs)

> serialization/json_deserialize                         time:   [141.49 ns 147.06 ns 153.92 ns]
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/bench_results.txt)

> serialization/zon_access                         time:   [21.568 ns 21.973 ns 22.474 ns]
>
> — [github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59…](https://github.com/zaim-abbasi/zon/blob/07267c711be5369658917addbc6f7334f59b19a4/crates/zon-core/benches/bench_results.txt)

</details>
