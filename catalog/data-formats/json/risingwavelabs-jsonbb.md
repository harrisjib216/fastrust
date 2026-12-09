# jsonbb (binary JSON value representation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> RisingWave's flat binary JSON value: parses 2.3x faster than serde_json's Value and copies subtrees 23x faster, but serializes and compares no faster, in 2023 benchmarks.

| | |
|---|---|
| **Beats** | serde_json 1.0.107's Value; also simd-json 0.12.0's OwnedValue and the jsonb crate 0.3.0 |
| **Claimed result** | jsonbb / jsonb / serde_json / simd_json: canada.parse() 4.7394 ms / 12.640 ms / 10.806 ms / 6.0767 ms; canada.to_json() 5.7694 ms / 20.420 ms / 5.5702 ms / 3.0548 ms; canada["type"] 39.181 ns / 316.51 ns / 67.202 ns / 27.102 ns; citm_catalog["areaNames"] 92.363 ns / 328.70 ns / 2.1190 µs / 1.9012 µs; from("1234567890") 26.840 ns / 91.037 ns / 45.130 ns / 21.513 ns; a == b 66.513 ns / 115.89 ns / 39.213 ns / 41.675 ns. Against serde_json, parse is 2.28x faster, subobject extraction 22.9x, key lookup 1.72x and from() 1.68x, while to_json is 0.97x and equality 0.59x (derived from page data). |
| **Workload** | Parsing, serializing and indexing canada.json and citm_catalog.json, constructing a value from a string, and comparing two values |
| **Metric** | time |
| **Measured** | 2023-10 |
| **Last commit** | 2026-11-05 |
| **Platforms** | Any Rust target |
| **Install** | cargo add jsonbb |
| **Links** | [repository](https://github.com/risingwavelabs/jsonbb) · [documentation](https://docs.rs/jsonbb) · [benchmark](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md) |

## Verdict

Parsing canada.json into jsonbb took 4.7394 ms against 10.806 ms for serde_json (2.3x) and 6.0767 ms for simd-json, and extracting a 17-pair subobject took 92.363 ns against 2.1190 µs (23x). But serializing back to JSON was slightly slower than serde_json and 1.9x slower than simd-json, equality was slower than both, and a key lookup was faster than serde_json but slower than simd-json. The numbers are from 2023 against serde_json 1.0.107 on an unnamed machine.

**Why tier C:** First-party; the criterion bench is in the repository, but the README gives no CPU, OS or rustc version, and the results date from 2023-10.

## Use it when

- Storing many JSON values (for example in a database column or message) that are parsed once and then indexed or sliced
- Extracting subobjects, where the flat layout avoids per-string allocation

## Skip it when

- Serialization or value comparison dominate: serde_json and simd-json were as fast or faster
- You deserialize into typed structs with serde rather than working with a generic value

## How it is fast

A whole JSON value lives in one contiguous buffer in post-order, so the parser appends nodes without allocating per string, array or object, subtrees can be copied with memcpy, and object keys are sorted for binary search.

## What it costs

- jsonbb's encoding of canada.json was larger than jsonb's (2,117,412 vs 1,892,844 bytes)
- Values are immutable once built; changes go through a Builder

## Problems with the evidence

- Results date from 2023-10 against serde_json 1.0.107, simd-json 0.12.0 and jsonb 0.3.0; the crate now depends on simd-json 0.13
- No CPU, OS or rustc version given
- simd-json was parsed to OwnedValue; its borrowed mode would be faster

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> | item[^0]                    | jsonbb    | [jsonb]   | [serde_json]   | [simd_json]    |
>
> — [github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541a…](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md)

> | `canada.parse()`            | 4.7394 ms | 12.640 ms | 10.806 ms      | 6.0767 ms [^1] | | `canada.to_json()`          | 5.7694 ms | 20.420 ms | 5.5702 ms      | 3.0548 ms      | | `canada.size()`             | 2,117,412 B | 1,892,844 B |            |                | | `canada["type"]`[^2]        | 39.181 ns[^2.1] | 316.51 ns[^2.2] | 67.202 ns [^2.3] | 27.102 ns [^2.4] | | `citm_catalog["areaNam…
>
> — [github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541a…](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md)

> [jsonb]: https://docs.rs/jsonb/0.3.0/jsonb/ [serde_json]: https://docs.rs/serde_json/1.0.107/serde_json/ [simd_json]: https://docs.rs/simd-json/0.12.0/simd_json/
>
> — [github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541a…](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md)

> [^1]: Parsed to [`simd_json::OwnedValue`](https://docs.rs/simd-json/0.12.0/simd_json/value/owned/enum.Value.html) for fair.
>
> — [github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541a…](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md)

> [^3]: `citm_catalog["areaNames"]` returns an object with 17 key-value string pairs.
>
> — [github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541a…](https://github.com/risingwavelabs/jsonbb/blob/26ac9c660bd42d9a4195ad85c541aec4d5ea99df/README.md)

</details>
