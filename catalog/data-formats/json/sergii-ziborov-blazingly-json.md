# blazingly-json (focused serde-compatible JSON engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> serde-compatible JSON engine at 0.98-1.56x serde_json on generic paths, with 6-7x only through its borrowed tape and layout-specific recognizer.

| | |
|---|---|
| **Beats** | serde_json 1.0.157 (default features) in the same build; simd-json 0.19 and sonic-rs 0.5 also shown |
| **Claimed result** | Against serde_json: small borrowed typed message 1.32x; 76.5 KB document into an owned Value 0.98x; read-only Document 6.19x; 15 MB Vec<Record> from_str 1.10x, from_reader 1.56x; serialize 1.07x; 1,000,000 u64 1.17x, f64 1.12x |
| **Workload** | Synthetic small typed messages, a 76.5 KB document, a 15 MB array of records and large integer/float arrays; MCP JSON-RPC requests in older snapshots |
| **Metric** | throughput relative to serde_json (median of three run medians) |
| **Hardware** | Intel Core Ultra 7 255U, pinned to one performance core |
| **OS** | Windows (x86_64-pc-windows-gnu) |
| **Toolchain** | Rust 1.97.1, opt-level 3, LTO, one codegen unit (sonic-rs built with target-cpu=native) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any; no_std without default features |
| **Install** | cargo add blazingly-json |
| **Links** | [repository](https://github.com/sergii-ziborov/blazingly-json) · [documentation](https://docs.rs/blazingly-json) · [benchmark](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md) |

## Verdict

The README claims parity or modest gains on generic serde paths and backs it: 1.32x on a small borrowed typed message, 1.10x on a 15 MB Vec<Record> with from_str, 1.07x serializing, 0.98x into an owned Value (from_slice is 0.94x). Larger factors need its non-serde APIs: 6.19x with a read-only Document tape, about 7x with an exact canonical-layout recognizer. It says itself that sonic-rs's Value is faster and that the data is synthetic on one laptop.

**Why tier A:** First-party, but benchmarks are in the repository and the README states the CPU, core pinning, OS target, rustc version, profile settings and date.

## Use it when

- Protocol payloads (JSON-RPC, MCP) where you can use its borrowed or generated-codec APIs
- You want a small dependency tree and correctly rounded float parsing

## Skip it when

- You need the full serde_json surface
- Building owned Values quickly (sonic-rs is much faster)

## How it is fast

Borrows envelopes from the input instead of building a mutable DOM, serializes responses directly, reads whole inputs before parsing, and offers an exact schema-aware recognizer for producers that emit a canonical layout.

## What it costs

- from_reader holds the whole document in memory
- Supported surface is limited to what its call sites needed

## Problems with the evidence

- Synthetic data on one laptop under Windows
- Generic serde paths are within about 0.94x to 1.56x of serde_json
- Older 0.1.9 tables were not re-run for 0.2.0

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Local Windows measurements on 8 December 2026, Intel Core Ultra 7 255U pinned to a performance core (logical processor 0) at high priority, Rust 1.97.1, `x86_64-pc-windows-gnu`, `opt-level = 3`, LTO, one codegen unit.
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | small borrowed typed message, `from_str` | 1.32x | 1.00x | 0.76x | 1.02x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 76.5 KB document into an owned `Value` | 0.98x | 1.00x | 1.07x | 7.00x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 76.5 KB document into a read-only `Document` | 6.19x | - | - | - |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 15 MB `Vec<Record>`, `from_str` | 1.10x | 1.00x | 0.71x | 1.09x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 15 MB `Vec<Record>`, `from_reader` (in memory) | 1.56x | 1.00x | - | 1.80x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | serialize 54,171 records, `to_string` | 1.07x | 1.00x | 0.86x | 0.86x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 1,000,000 `u64` into `Vec<u64>` | 1.17x | 1.00x | 0.68x | 0.88x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 1,000,000 `f64` into `Vec<f64>` | 1.12x | 1.00x | 0.75x | 0.97x |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> The generic serde paths are at parity with `serde_json` or modestly ahead, not multiples ahead. `from_slice` into `Vec<Record>` is 0.94x
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

</details>
