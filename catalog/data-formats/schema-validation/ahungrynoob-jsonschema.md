# @node-rs/jsonschema (napi-rs binding of the Rust jsonschema crate, against ajv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Schema validation](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A napi-rs wrapper of Rust's jsonschema crate that its own README shows to be about 14x slower than ajv.

| | |
|---|---|
| **Beats** | ajv 8 (the standard JavaScript JSON Schema validator, which compiles schemas to JavaScript functions) |
| **Claimed result** | MacBookPro16,1 (6-Core Intel Core i7, 2.6 GHz): @node-rs/jsonschema 2 642 863 ops/s, 92.86% slower than ajv's 36 997 776 ops/s on a two-property object schema |
| **Workload** | Validating one small object ({foo: 1, bar: 'abc'}) against a compiled two-property schema; the native validator receives JSON.stringify of the input |
| **Metric** | operations per second (benny) |
| **Hardware** | MacBook Pro (MacBookPro16,1), 6-core Intel Core i7 2.6 GHz, 32 GB |
| **OS** | macOS |
| **Toolchain** | ajv ^8.11.0; jsonschema crate 0.16.0 through napi-rs 2; Node.js version not stated |
| **Measured** | 2022-10-24 |
| **Last commit** | 2022-10-24 |
| **Platforms** | Prebuilt for Windows, macOS, Linux (glibc and musl), Android arm64 and FreeBSD x64 (Node 12 to 16 listed) |
| **Install** | yarn add @node-rs/jsonschema |
| **Links** | [repository](https://github.com/ahungrynoob/jsonschema) · [documentation](https://www.npmjs.com/package/@node-rs/jsonschema) · [benchmark](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/README.md) |

## Verdict

Moving JSON Schema validation into Rust does not pay off here, and the README says so: 'ajv is much faster than this lib.' Its own benchmark gives 2,642,863 ops/s against ajv's 36,997,776 (ajv about 14x faster, derived from page data) on a small object schema. The Rust side takes a JSON string, so each call pays for serialization and a serde parse before validating, while ajv's generated JavaScript checks the object in place.

**Why tier C:** First-party benny run with the hardware listed and the benchmark file committed; no Node.js or package versions beyond the manifests, single schema, from 2022.

## Use it when

- Rarely: perhaps if you already hold JSON text and want the Rust crate's draft 2019-09 semantics

## Skip it when

- You want fast JSON Schema validation in Node.js: use ajv

## How it is fast

It is not faster. Each call crosses into Rust with a JSON string that must be parsed into serde values before validation, while ajv compiles the schema to a specialised JavaScript function that V8 optimises and that reads the object directly.

## What it costs

- Inputs must be JSON strings
- A native addon per platform

## Problems with the evidence

- Single tiny schema; larger documents might narrow or widen the gap
- Benchmark and package are from 2022 and pin jsonschema 0.16.0, far behind the current crate

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> > A node package based on jsonschema-rs for performing JSON schema validation.
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/README.md)

> **[ajv](https://github.com/ajv-validator/ajv) is much faster than this lib.**
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/README.md)

> Model Identifier:	MacBookPro16,1 Processor Name:	6-Core Intel Core i7 Processor Speed:	2.6 GHz
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/README.md)

>   @node-rs/jsonschema::validate:     2 642 863 ops/s, ±1.42%    | slowest, 92.86% slower    ajv::validate:     36 997 776 ops/s, ±0.46%   | fastest
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/README.md)

> nativeValidator(inputStr)
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/benchmark/bench.ts)

> const inputStr = JSON.stringify(input)
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/benchmark/bench.ts)

> jsonschema = { version = "0.16.0", default-features = false, features = [ "draft201909" ] }
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/Cargo.toml)

> "ajv": "^8.11.0",
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/package.json)

> "license": "MIT",
>
> — [github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f2…](https://github.com/ahungrynoob/jsonschema/blob/aca9788489a6b7b977dd53ffc1f259ca91a9b962/package.json)

</details>
