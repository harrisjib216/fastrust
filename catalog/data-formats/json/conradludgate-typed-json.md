# typed-json (typed json! macro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> A drop-in typed replacement for serde_json's json! macro that serializes a one-off document about 5x faster because it never builds a Value tree.

| | |
|---|---|
| **Beats** | serde_json::json! (builds a serde_json::Value tree) followed by serde_json::to_string |
| **Claimed result** | serialize_string median: serde_json 807 ns, typed_json 153.3 ns, typed_json_core (serde-json-core into a heapless::String) 228.8 ns; means 824.9 ns vs 156 ns. typed_json is about 5.3x faster than serde_json::json! + to_string at the median (derived from page data). |
| **Workload** | Building a deeply nested JSON document with the json! macro and serializing it to a String with serde_json::to_string |
| **Metric** | time per document (divan median and mean) |
| **Measured** | 2023-11 |
| **Last commit** | 2023-11-10 |
| **Platforms** | Any Rust target; no_std (core only) with default features off |
| **Install** | cargo add typed-json |
| **Links** | [repository](https://github.com/conradludgate/typed-json) · [documentation](https://docs.rs/typed-json) · [benchmark](https://github.com/conradludgate/typed-json/blob/8093db84a5d134f36bf5ec798a0485d07c217c19/README.md) |

## Verdict

Its one published benchmark supports the claim: building and serializing the same nested document took a 153.3 ns median against 807 ns for serde_json's json! macro, because no Value tree is allocated. The numbers are from 2023 on an unstated machine, and a #[derive(Serialize)] struct, the other common way to emit a fixed shape, was not compared.

**Why tier C:** First-party divan output in the README with the benchmark code in the repository (benches/serialize_string.rs), but no CPU, OS or rustc version.

## Use it when

- You emit one-off JSON bodies with json! on a hot path (API responses, log lines)
- You want json! syntax in no_std code (with serde-json-core)

## Skip it when

- You need to inspect or modify the document as a Value after building it
- You already have a #[derive(Serialize)] struct for the shape; it avoids the Value tree as well

## How it is fast

The macro expands to an anonymous type implementing Serialize for exactly the document you wrote, with your expressions as fields, so serializing it writes straight to the output with zero allocations instead of first building a heap-allocated serde_json::Value map and vector tree.

## What it costs

- Each json! call site creates its own type, which adds compile time and code size
- The result is a Serialize value, not a serde_json::Value

## Problems with the evidence

- Single first-party run from November 2023 with no hardware stated
- Not compared against a derived Serialize struct, the usual allocation-free way to emit a fixed shape
- No commits since 2023; compatibility is stated against serde_json 1.0.108 syntax

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-08</summary>

> This crate provides a typed version of [`serde_json::json!()`](https://docs.rs/serde_json/latest/serde_json/macro.json.html). What does that mean? It means it performs 0 allocations and it creates a custom type for the JSON object you are representing. For one-off JSON documents, this ends up being considerably faster to encode.
>
> — [github.com/conradludgate/typed-json/blob/8093db84a5d134f36bf5ec798a…](https://github.com/conradludgate/typed-json/blob/8093db84a5d134f36bf5ec798a0485d07c217c19/README.md)

> The following benchmarks indicate serializing a complex deeply-nested JSON document to a `String`.  > Note: the `typed_json_core` benchmark uses [`serde-json-core`](https://docs.rs/serde-json-core/latest/serde_json_core/index.html) to encode to a `heapless::String`.  ```sh Timer precision: 41 ns serialize_string    fastest       │ slowest       │ median        │ mean          │ samples │ iters ├─ …
>
> — [github.com/conradludgate/typed-json/blob/8093db84a5d134f36bf5ec798a…](https://github.com/conradludgate/typed-json/blob/8093db84a5d134f36bf5ec798a0485d07c217c19/README.md)

</details>
