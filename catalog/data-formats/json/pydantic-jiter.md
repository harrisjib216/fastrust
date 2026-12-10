# jiter (Pydantic's JSON parser, JsonValue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pydantic's JSON parser; its README has JsonValue parsing 1.2x-6.8x faster than serde_json::Value, but against a serde_json built with slow non-default features.

| | |
|---|---|
| **Beats** | serde_json 1.0.151 parsing into serde_json::Value (from_slice), built with the non-default preserve_order, arbitrary_precision and float_roundtrip features; typed struct deserialization was not compared |
| **Claimed result** | jiter JsonValue vs serde_json::Value: whole json-cases corpus 22.15ms vs 90.38ms (4.1x); medium_response 2.2µs vs 6.8µs (3.1x); pass1 1.8µs vs 5.3µs (3.0x); string_array 751ns vs 3.0µs (4.0x); unicode_dense 152ns vs 177ns (1.2x); floats_array 19.2µs vs 117.2µs (6.1x); long_significand_floats 13.9µs vs 94.7µs (6.8x); pass2 785ns vs 576ns (0.7x, jiter slower) |
| **Workload** | Parse a document into an untyped value tree: small fixture files (pass1/pass2 from JSON_checker, a medium API response, arrays of strings, floats, ints and booleans, a generated 1000-array file of numbers), plus the json-cases corpus of about 2800 documents, most small and over half malformed, timed as one pass over the lot. jiter parses with a reused JsonValueScratch; serde_json with from_slice into Value. |
| **Metric** | time |
| **Toolchain** | cargo bench with the workspace bench profile (lto = true, opt-level = 3, codegen-units = 1); rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Any Rust target; SSE2 string and integer scanning on x86_64 and NEON on aarch64, with SWAR and scalar fallbacks elsewhere |
| **Install** | cargo add jiter |
| **Links** | [repository](https://github.com/pydantic/jiter) · [documentation](https://docs.rs/jiter) · [benchmark](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md) |

## Verdict

The README shows jiter's JsonValue parsing 1.2x to 6.8x faster than serde_json::Value and 4.1x over the whole json-cases corpus, with one row (pass2) where it is slower. But the serde_json side is built with preserve_order (an IndexMap per object) and arbitrary_precision (numbers kept as strings), both off by default and both costly for Value, while jiter borrows strings from the input, reuses a scratch buffer and stores objects as plain vectors. The number-heavy rows, where the gap is largest, are the ones arbitrary_precision inflates most.

**Why tier C:** First-party README table; the criterion benchmark code and bench profile are public, but no CPU, OS or rustc version is stated.

## Use it when

- You parse many untyped JSON documents and only read a few fields, or can walk them with the Jiter iterator
- You need JSON parsing that feeds Python objects (the PythonParse interface pydantic-core uses)
- You need partial or truncated JSON (for example a stream still arriving) parsed, which serde_json rejects

## Skip it when

- You deserialize into typed structs: there is no published comparison with serde_json's derive path, only with Value
- You use serde_json with default features, where Value builds a BTreeMap and stores plain numbers; the published gap was measured against a slower configuration
- You need keyed lookups on large objects: JsonValue objects are vectors, so finding a key is a linear scan

## How it is fast

JsonValue borrows unescaped strings from the input (Cow<str>) and stores objects as a vector of key-value pairs, so there is no per-object hash map and no per-string allocation; a reusable JsonValueScratch keeps the parse stacks between documents. Strings and integers are scanned 16 bytes at a time with SSE2 on x86_64 and NEON on aarch64, and floats go through lexical-parse-float. The Jiter iterator interface skips building a tree at all when you know the schema.

## What it costs

- JsonValue borrows from the input buffer, so the buffer must outlive the value (or use the owned variant)
- Its own value type rather than serde_json::Value, so code written against serde_json's API needs porting; the serde Deserializer is an optional feature
- Dozens of unsafe blocks, mostly in the SIMD and string-decoding paths

## Problems with the evidence

- The serde_json baseline enables preserve_order, arbitrary_precision and float_roundtrip, none of them default; arbitrary_precision stores every number as its digit string, which most inflates the number rows (3.4x to 6.8x)
- jiter reuses one scratch across iterations while serde_json builds a fresh owned Value each time, so allocation work is not matched
- No CPU, OS or rustc version is given; the table carries no date, and git history shows it was last regenerated in the 0.17.0 release of 2026-09-12, when Cargo.lock pinned serde_json 1.0.151
- big.json is regenerated randomly on every run unless JITER_BENCH_SEED is set, and the json-cases corpus is a separate checkout whose revision changes the workload
- The standard json-benchmark files (twitter, canada, citm_catalog) were added to the bench suite in October 2026 but have no published numbers
- jiter is not in rust_serialization_benchmark
- The author of the competing blazingly-json crate measured jiter's input-borrowing tree on a 76.5 KB document at 1.64x the speed of serde_json 1.0.157's owned Value with default features (December 2026, Intel Core Ultra 7 255U, Windows, Rust 1.97.1), well under the README's 4.1x; the jiter version and the harness for that row are not published.
- For typed decoding, which the README does not cover, the serde-json-contenders benchmark (2026, x86-64 Linux, Rust 1.97.1, hardware cycle counts on a quieted host; it publishes no parser of its own) found jiter 0.17.0's serde::from_slice level with serde_json 1.0.154 on a small body (0.99x the cycles) and at 0.64x the cycles on another, while refusing integers above i64::MAX.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-10</summary>

> In particular, serde-json benchmarks use `serde_json::Value` which is significantly slower than deserializing
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | benchmark               | `jiter` iter | `jiter` value | `serde` value | `serde`/`jiter` |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | json_cases_all          |            - |       22.15ms |       90.38ms |            4.1x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | medium_response         |            - |         2.2µs |         6.8µs |            3.1x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | pass1                   |            - |         1.8µs |         5.3µs |            3.0x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | string_array            |        466ns |         751ns |         3.0µs |            4.0x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | unicode_dense           |        152ns |         152ns |         177ns |            1.2x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | floats_array            |       15.2µs |        19.2µs |       117.2µs |            6.1x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | long_significand_floats |       12.1µs |        13.9µs |        94.7µs |            6.8x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> | pass2                   |        304ns |         785ns |         576ns |            0.7x |
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/README.md)

> serde_json = { version = "1.0.87", features = [     "preserve_order",     "arbitrary_precision",     "float_roundtrip", ] }
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/Cargo.toml)

> name = "serde_json" version = "1.0.151"
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/Cargo.lock)

> let v = scratch.parse(black_box(json_data), false, PartialMode::Off).unwrap();
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/benches/main.rs)

> let value: Value = serde_json::from_slice(json_data).unwrap();
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/benches/main.rs)

> pub type JsonObject<'s> = Arc<Vec<(Cow<'s, str>, JsonValue<'s>)>>;
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/src/value.rs)

> Set `JITER_BENCH_SEED` to reproduce the generated data. If it is unset, each invocation generates a new dataset.
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/benches/README.md)

> small and over half of them malformed
>
> — [github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bda…](https://github.com/pydantic/jiter/blob/2b5ec63e505b44775e29b865c3161ea13bdad16b/crates/jiter/benches/README.md)

> [profile.bench] debug = true lto = true opt-level = 3 codegen-units = 1
>
> — [github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c…](https://github.com/pydantic/jiter/blob/ffaf768d349a16b9323d69db038ca4df802c8285/Cargo.toml)

> Local Windows measurements on 8 December 2026, Intel Core Ultra 7 255U pinned to a performance core (logical processor 0) at high priority, Rust 1.97.1,
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> Ratios are speed against `serde_json` 1.0.157 (default features) in the same build; above 1 is faster.
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | 76.5 KB document into a read-only `Document` | 6.19x | - | - | - |
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> Compare it with the input-borrowing trees (simd-json borrowed value 1.79x, jiter 1.64x, serde_json_borrow 1.83x) rather than with an owned `Value`.
>
> — [github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557…](https://github.com/sergii-ziborov/blazingly-json/blob/ae100324b19293275a557484d9d526df112e6660/README.md)

> | jiter | 0.17.0 | decode-only candidate | SSE2 | `serde::from_slice` |
>
> — [github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b3…](https://github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b33e8f16e1540ee9eb252/README.md)

> | serde_json | 1.0.154 | baseline | none (SWAR + `memchr`) | `from_slice`, `to_vec`, `to_writer`; also built with `float_roundtrip` |
>
> — [github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b3…](https://github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b33e8f16e1540ee9eb252/README.md)

> jiter is level with serde_json on json-small at 0.99× | `jiter`"), but decodes echo-post at 0.64× | `jiter`").
>
> — [github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b3…](https://github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b33e8f16e1540ee9eb252/README.md)

> It refuses integers above `i64::MAX`, so it cannot decode the ints workloads.
>
> — [github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b3…](https://github.com/getkono/serde-json-contenders/blob/7c4e50f557e7ec44db2b33e8f16e1540ee9eb252/README.md)

</details>
