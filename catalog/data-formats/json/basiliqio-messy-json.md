# messy_json (schema-driven JSON parser for dynamic documents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> JSON parser driven by a schema built at run time; a little faster than serde_json::Value on tiny documents and slower than derived serde structs.

| | |
|---|---|
| **Beats** | serde_json::Value (and #[derive(Deserialize)] structs alongside) |
| **Claimed result** | Directional only: faster than serde_json::Value on the nested and simple objects, on par on the object with optional fields, slower than derived serde deserializers on all three (timings only in violin plots) |
| **Workload** | Deserialize {"hello": {"hola": "world"}} and {"hello": "world"} against a runtime schema, including one schema with three optional fields |
| **Metric** | Average time per deserialization (Criterion violin plots) |
| **Hardware** | Intel i9-9900K @ 4.7GHz, 32 GB RAM |
| **OS** | Arch Linux, kernel 5.11.16-arch1-1 |
| **Toolchain** | rustc 1.51.0 |
| **Measured** | 2021-04 |
| **Last commit** | 2021-05-20 |
| **Platforms** | Any |
| **Install** | cargo add messy_json |
| **Links** | [repository](https://github.com/basiliqio/messy_json) · [documentation](https://docs.rs/messy_json) · [benchmark](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md) |

## Verdict

On three tiny documents messy_json was faster than serde_json::Value on two and on par on the third (a struct with optional fields), and slower than serde's derived deserializers on all three. The results are only in violin plots, the documents are one to two keys, and the project has been inactive since May 2021.

**Why tier D:** Directional statements with numbers only in Criterion violin SVGs; the CPU, kernel and rustc version are stated.

## Use it when

- The document shape is only known at run time but you can describe it as a schema
- You currently parse into serde_json::Value and then validate by hand

## Skip it when

- The shape is known at compile time: derived serde structs were faster in every case
- You need sustained maintenance or large-document numbers

## How it is fast

The schema is known at parse time, so the deserializer builds typed values directly and borrows strings with Cow instead of building a generic map of Values and converting afterwards.

## What it costs

- Schemas are built at run time and checked during parsing

## Problems with the evidence

- Only three one- or two-key documents were benchmarked
- Numbers are only in SVG violin plots
- Optional fields cost enough to erase the lead over serde_json::Value

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - CPU		: Intel i9-9900K @ 4.7Ghz
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

> - Kernel	: `5.11.16-arch1-1`
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

> - Rust		: `rustc 1.51.0 (2fd73fabe 2021-03-23)`
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

> The results show that `messy_json` is slower than macro-generated deserializer but faster than using
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

> The results show that `messy_json` is slower than macro-generated deserializer and on par with [`serde_json`'s `Value`](https://docs.serde.rs/serde_json/value/enum.Value.html).
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

> The results show that `messy_json` is slower than macro-generated deserializer but is still faster than [`serde_json`'s `Value`](https://docs.serde.rs/serde_json/value/enum.Value.html).
>
> — [github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b2…](https://github.com/basiliqio/messy_json/blob/aa4f6dfbb5bb2a40ee03e7c1cac0b22c4893db59/README.md)

</details>
