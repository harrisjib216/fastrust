# jsonschema-rs (JSON Schema validator, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Python bindings to the Rust jsonschema crate; hundreds of times faster than the pure-Python jsonschema on real API documents in its own benchmark.

| | |
|---|---|
| **Beats** | jsonschema 4.26.0, the reference pure-Python validator; fastjsonschema 2.22.3, which generates Python code from a schema |
| **Claimed result** | README: 215-15,699x faster than jsonschema for complex schemas and large instances, 12-2,623x faster than fastjsonschema except validate on the invalid Fast instance (x0.87); JsonTextValidator 2.5-9.9x faster than json.loads plus is_valid. Table, jsonschema-rs validate vs jsonschema: OpenAPI 1.36 ms vs 558.98 ms (x411.53), Swagger 1.86 ms vs 999.11 ms (x537.93), GeoJSON 553.42 µs vs 762.98 ms (x1,378.66), CITM 361.58 µs vs 77.67 ms (x214.81), Fast valid 159.97 ns vs 33.17 µs (x207.37), Fast invalid 1.01 µs vs 4.96 µs (x4.91), FHIR 770.99 ns vs 12.10 ms (x15,698.66), Recursive 4.55 µs vs 1.22 s (x267,516.04). Against fastjsonschema: x86.36, x38.84, x17.73, x12.40, x12.40, x0.87, x2,622.53, x226.39 |
| **Workload** | Validate pre-parsed Python objects against a compiled validator: OpenAPI 3.0 (Zuora API, 4.5 MB instance), Swagger (Kubernetes API, 3.0 MB), GeoJSON (Canadian border, 2.1 MB), CITM catalog (501 KB), fastjsonschema's small valid and invalid instances, a FHIR patient against the 3.3 MB FHIR schema, and a recursive schema. Schema compilation is not timed. |
| **Metric** | latency |
| **Toolchain** | Python 3.14.7, Rust 1.99.0; jsonschema-rs from the repository, jsonschema 4.26.0, fastjsonschema 2.22.3 |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython wheels (abi3, 3.10+) for Linux, macOS and Windows |
| **Install** | pip install jsonschema-rs |
| **Links** | [repository](https://github.com/stranger6667/jsonschema) · [documentation](https://pypi.org/project/jsonschema-rs/) · [benchmark](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md) |

## Verdict

The Python package claims 215-15,699x over jsonschema for complex schemas and large instances, and its table shows exactly that range on six of eight cases, with a seventh (Recursive) far beyond it. Against fastjsonschema the lead is 12x-2,623x except on a tiny invalid instance, where building the error makes jsonschema-rs slower. The extremes come from cases the library has specific optimizations for; the typical gain on real API documents is 200x-1,400x over jsonschema and 12x-86x over fastjsonschema.

**Why tier C:** First-party; the pytest-benchmark code and inputs are public and the Python and Rust versions are stated, but no CPU or OS, and no independent comparison was found.

## Use it when

- You validate large documents or high request volumes against fixed schemas from Python
- You validate JSON text as it arrives: JsonTextValidator skips json.loads entirely (2.5-9.9x faster than json.loads plus is_valid)

## Skip it when

- Most of your instances are small and invalid and you need the error: validate on the invalid Fast instance was slower than fastjsonschema (x0.87) and only 4.91x faster than jsonschema
- You rely on jsonschema's Python extension points (custom validators via its classes, its error tree API), which jsonschema-rs does not mirror

## How it is fast

The schema is compiled once in Rust into a tree of keyword validators with references resolved and regexes prepared; validation converts nothing back to Python unless an error is reported. jsonschema interprets the schema in Python for every instance, and fastjsonschema generates Python code that still runs in the interpreter. JsonTextValidator can also validate JSON text without building Python objects at all.

## What it costs

- A different Python API from jsonschema (validator_for, iter_errors and evaluate rather than its class hierarchy)
- A compiled dependency

## Problems with the evidence

- First-party benchmark with no CPU or OS stated
- jsonschema is timed through is_valid while the jsonschema-rs column uses validate, which raises with a full error; on the invalid Fast instance jsonschema-rs is_valid took 239.99 ns against validate's 1.01 µs
- The FHIR and Recursive extremes (15,699x and 267,516x) come from cases jsonschema-rs has dedicated optimizations for (keyed oneOf dispatch, memoized recursion); the README's range already leaves Recursive out
- The benchmark measures validation of already-parsed objects; schema compilation (10.28 µs to 16.66 ms in jsonschema-rs) is not compared

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - **215-15,699x** faster than `jsonschema` for complex schemas and large instances
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/README.md)

> - **12-2,623x** faster than `fastjsonschema` on CPython, except `validate` on the invalid `Fast` instance (x0.87)
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/README.md)

> documents this is 2.5-9.9x faster than `json.loads` followed by `is_valid`, and 1.3-2.3x faster than `orjson.loads` followed by `is_valid`.
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/README.md)

> - [jsonschema](https://pypi.org/project/jsonschema/) (v4.26.0) - [fastjsonschema](https://pypi.org/project/fastjsonschema/) (v2.22.3)
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Benchmark     | fastjsonschema | jsonschema    | jsonschema-rs (validate) | jsonschema-rs codegen (validate) |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | OpenAPI       | 117.31 ms (**x86.36**) | 558.98 ms (**x411.53**) | 1.36 ms | 903.38 µs |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Swagger       | 72.14 ms (**x38.84**) | 999.11 ms (**x537.93**) | 1.86 ms | 1.22 ms |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Canada (GeoJSON) | 9.81 ms (**x17.73**) | 762.98 ms (**x1,378.66**) | 553.42 µs | 339.82 µs |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | CITM Catalog  | 4.48 ms (**x12.40**) | 77.67 ms (**x214.81**) | 361.58 µs | 202.45 µs |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Fast (Valid)  | 1.98 µs (**x12.40**) | 33.17 µs (**x207.37**) | 159.97 ns | 139.99 ns |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Fast (Invalid) | 880.97 ns (**x0.87**) | 4.96 µs (**x4.91**) | 1.01 µs | 511.01 ns |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | FHIR          | 2.02 ms (**x2,622.53**) | 12.10 ms (**x15,698.66**) | 770.99 ns | 600.99 ns |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Recursive     | 1.03 ms (**x226.39**) | 1.22 s (**x267,516.04**) | 4.55 µs | 1.51 µs |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> | Fast (Invalid) | 239.99 ns | 153.97 ns (**x1.56**) | 1.01 µs | 511.01 ns (**x1.98**) |
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> You can find benchmark code in benches/, Python version `3.14.7`, Rust version `1.99.0`.
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/BENCHMARKS.md)

> return jsonschema.validators.validator_for(schema)(schema).is_valid, instance
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/benches/bench.py)

> return jsonschema_rs.validator_for(schema).validate, instance
>
> — [github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb…](https://github.com/stranger6667/jsonschema/blob/673f7214e180dda16bae1436ccb312869deb1aed/crates/jsonschema-py/benches/bench.py)

</details>
