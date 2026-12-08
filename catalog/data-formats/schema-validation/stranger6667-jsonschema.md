# jsonschema (JSON Schema validator, compiled Validator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Schema validation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> The most used Rust JSON Schema validator; its own suite validates 4.3x-114x faster than boon and 112x-1,843x faster than valico, with outliers above 450x from targeted optimizations.

| | |
|---|---|
| **Beats** | valico 4.0.0, the earlier default Rust validator, plus jsonschema_valid 0.5.2 and boon 0.6.1; jsonschema itself is now by far the most downloaded validator |
| **Claimed result** | Validation time, jsonschema vs boon 0.6.1: OpenAPI 973.73 µs vs 6.16 ms (x6.32), Swagger 1.14 ms vs 9.10 ms (x8.01), GeoJSON 138.74 µs vs 15.87 ms (x114.36), CITM 235.40 µs vs 1.01 ms (x4.30), Fast valid 59.80 ns vs 285.93 ns (x4.78), Fast invalid 35.72 ns vs 385.81 ns (x10.80), FHIR 374.10 ns vs 170.19 µs (x454.93), Recursive 2.58 µs vs 25.25 ms (x9795.96). Against valico 4.0.0 (five of eight cases; it can't run the Draft 4 and Recursive ones): GeoJSON 255.66 ms (x1842.73), CITM 26.41 ms (x112.20), Fast valid 3.25 µs (x54.41), Fast invalid 3.35 µs (x93.73), FHIR 1.64 ms (x4371.02). Against jsonschema_valid 0.5.2: OpenAPI 638.48 ms (x655.71), CITM 2.52 ms (x10.72). README summary: 112-1,843x over valico and 11-656x over jsonschema_valid for complex schemas, 4.3-114x over boon |
| **Workload** | Validate an already-parsed serde_json::Value against a schema compiled once before timing: OpenAPI 3.0 meta-schema over the 4.5 MB Zuora spec, Swagger 2.0 over the Kubernetes spec, the GeoJSON FeatureCollection schema over the Canada border, an inferred schema over citm_catalog, a 595-byte schema over a 55-60 byte instance (valid and invalid), the 3.3 MB FHIR R4 schema over a 2.1 KB patient, and a recursive dictionary-entry schema; jsonschema timed with validate, the others with their validate calls. Criterion, one run per library. |
| **Metric** | time |
| **Toolchain** | Rust 1.99.0; workspace release profile (lto = "fat", codegen-units = 1), inherited by cargo bench |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target, including wasm32 (without the HTTP and file resolvers); Python and Ruby bindings ship from the same repository |
| **Install** | cargo add jsonschema (cargo add jsonschema --no-default-features to drop the HTTP resolver and its TLS stack) |
| **Links** | [repository](https://github.com/Stranger6667/jsonschema) · [documentation](https://docs.rs/jsonschema) · [benchmark](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md) |

## Verdict

The suite compiles every library's schema once outside the timed loop and times only validation of the same parsed instances, so the comparison is like for like, and the README's ranges (112x-1,843x over valico, 4.3x-114x over boon on most cases) match the November 2026 table. The extreme rows are real but narrow: FHIR (x454.93 over boon) and Recursive (x9795.96) come from targeted optimizations, a discriminator shortcut for oneOf and memoization of recursive oneOf, added for schemas the author put in the suite.

**Why tier C:** First-party table; the criterion benchmarks and data are public and the Rust version (1.99.0) is stated, but no CPU or OS is given.

## Use it when

- Validating many instances against the same schema: build the Validator once and reuse it
- Large schemas with tagged unions or recursion (OpenAPI, FHIR, configuration formats), where the measured gaps were largest
- Schemas fixed at build time, where the validator macro removes runtime compilation and speeds validation further

## Skip it when

- You validate a schema once against one small instance: schema compilation, which this table doesn't include, dominates
- You already use boon and rely on its output formats or its exact error hierarchy; the gap on small, simple schemas was 4x-11x, which may not matter for occasional validation
- You cannot afford its dependency tree with default features (reqwest, rustls and aws-lc-rs for HTTP $ref resolution); turn them off

## How it is fast

validator_for compiles the schema once into a tree of keyword validators with $refs resolved, regexes and formats prepared, and an is_valid path that stops at the first failure without building errors. Specific shortcuts cover common shapes: oneOf/anyOf branches keyed by a const or enum property (FHIR's resourceType) check only the matching branch, recursive oneOf/anyOf results are memoized, and patterns such as ^\S*$ scan bytes. With the macros feature, #[jsonschema::validator] generates Rust code for a schema known at build time, 1.4x-4.5x faster again in the suite.

## What it costs

- Default features pull in an HTTP client and TLS stack (reqwest, rustls, aws-lc-rs) for remote $ref resolution, which costs compile time and binary size
- Compiling a large schema takes time and memory up front; the speed shows when a Validator is reused
- Frequent releases (0.39 in January 2026 to 0.65 in December) with API changes between minor versions
- MSRV 1.85

## Problems with the evidence

- First-party benchmark, no CPU or OS stated, and no independent comparison found; the tables are regenerated by the author (last on 2026-11-12)
- The FHIR and Recursive cases were added to the suite by the author (FHIR in November 2025, Recursive with the 0.39.0 memoization of January 2026) and are the cases jsonschema has specific optimizations for; the README's headline extremes (>1,000,000x, >9000x) come from them
- valico runs only five of the eight cases and jsonschema_valid six, so the per-library ranges cover different cases; the 112x-1,843x valico range leaves out its Fast rows (x54.41, x93.73) and its FHIR row (x4371.02)
- The overview describes Recursive as a 1.4 KB schema using $dynamicRef with a 449 B instance, but the repository's files are a 21 KB draft-07 schema with plain $ref and a 4.7 KB instance; the note that valico ignores 2020-12 keywords there doesn't fit a draft-07 schema
- Only validation of a pre-parsed value is timed; schema compilation (build) is benchmarked separately but not published in the comparison
- valico 4.0.0 and jsonschema_valid 0.5.2 date from 2023 and are little maintained, so the large factors over them say more about those crates than about current alternatives

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> - [valico](https://crates.io/crates/valico) (v4.0.0) - [jsonschema-valid](https://crates.io/crates/jsonschema-valid) (v0.5.2) - [boon](https://crates.io/crates/boon) (v0.6.1)
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Benchmark     | jsonschema_valid | valico        | boon          | jsonschema (validate) |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | OpenAPI       | 638.48 ms (**x655.71**) | - | 6.16 ms (**x6.32**) | 973.73 µs              |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Swagger       | - | - | 9.10 ms (**x8.01**) | 1.14 ms                |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | GeoJSON       | 16.39 ms (**x118.15**) | 255.66 ms (**x1842.73**) | 15.87 ms (**x114.36**) | 138.74 µs              |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | CITM Catalog  | 2.52 ms (**x10.72**) | 26.41 ms (**x112.20**) | 1.01 ms (**x4.30**) | 235.40 µs              |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Fast (Valid)  | 997.44 ns (**x16.68**) | 3.25 µs (**x54.41**) | 285.93 ns (**x4.78**) | 59.80 ns               |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Fast (Invalid) | 219.39 ns (**x6.14**) | 3.35 µs (**x93.73**) | 385.81 ns (**x10.80**) | 35.72 ns               |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | FHIR          | 549.97 ms (**x1470114.94**) | 1.64 ms (**x4371.02**) | 170.19 µs (**x454.93**) | 374.10 ns              |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Recursive     | - | - | 25.25 ms (**x9795.96**) | 2.58 µs                |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> `valico` does not support the Draft 4 schemas (OpenAPI, Swagger): it rejects a boolean `exclusiveMinimum` and accepts any value at a `$ref` to the Draft 4 meta-schema. It also ignores 2020-12 keywords (Recursive).
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> `jsonschema_valid` rejects valid Swagger instances under Draft 4 and panics while building the Recursive schema.
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> | Recursive| Nested data with `$dynamicRef`                 | 1.4 KB      | 449 B         |
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> Rust version is `1.99.0`.
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/README.md)

> - **112-1,843x** faster than `valico` and **11-656x** faster than `jsonschema_valid` for complex schemas (**>1,000,000x** on FHIR) - Generally **4.3-114x** faster than `boon`, **>450x** on FHIR, and **>9000x** for recursive schemas
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/README.md)

> validates roughly **1.4-4.5x** faster than the runtime validator across our benchmark schemas.
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/README.md)

> |b, instance| b.iter(|| schemas.validate(instance, id).is_ok()),
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/benches/boon.rs)

> |b, instance| b.iter(|| validator.validate(instance).is_valid()),
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark-suite/benches/valico.rs)

> "$schema": "http://json-schema.org/draft-07/schema#",
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/benchmark/data/recursive_schema.json)

> - `oneOf` and `anyOf` whose branches each require a property fixed to a distinct string validate only the branch matching the instance's value.
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/CHANGELOG.md)

> - Recursive schemas with `oneOf`/`anyOf`: ~4000x faster via memoization.
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/CHANGELOG.md)

> [profile.release] lto = "fat" codegen-units = 1
>
> — [github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/Stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/Cargo.toml)

</details>
