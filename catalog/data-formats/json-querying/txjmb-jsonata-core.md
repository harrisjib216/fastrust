# jsonata-core (JSONata engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust JSONata engine passing all 2013 reference tests; 3.5x-35x faster than jsonata-js on compiled expressions in its own benchmarks.

| | |
|---|---|
| **Beats** | jsonata-js 2.3.2, the JavaScript reference implementation, on Node.js v20.20.2, compiling each expression once and evaluating it in a loop |
| **Claimed result** | Time per benchmark row, jsonata-core (pure Rust) vs jsonata-js: simple path 0.716 vs 16.860; array sum (10000 elements) 2.524 vs 8.850; array filtering 2.059 vs 50.840; filter by category (100 products) 2.173 vs 51.430; complex transformation 8.637 vs 84.320; top rated products 1.058 vs 37.180. Python binding jsonatapy vs JS by category: 3.3x to 11.9x faster |
| **Workload** | JSONata expressions over small documents and 100-product e-commerce data: paths, array aggregates and filters, object construction, string functions, higher-order functions; compile once, evaluate in a timed loop |
| **Metric** | time per benchmark loop (minimum of 5 trials) |
| **Hardware** | Dedicated Mac Mini (Apple Silicon) |
| **OS** | macOS |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; Python wheels (jsonatapy), a C library and WebAssembly |
| **Install** | cargo add jsonata-core |
| **Links** | [repository](https://github.com/txjmb/jsonata-core) · [documentation](https://docs.rs/jsonata-core) · [benchmark](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md) |

## Verdict

Evaluated as a Rust library with expressions compiled once, jsonata-core was faster than the reference implementation on every row published, from 3.5x on a 10,000-element sum (2.524 against 8.850) to about 35x for a top-rated-products query (1.058 against 37.180). The README's headline "~6x faster on average" is for the Python binding, which pays conversion costs; numbers are from a single Mac Mini with no rustc version (derived from page data).

**Why tier C:** First-party; public harness and versions of every implementation, minimum of 5 trials on dedicated hardware, but the machine is only described as an Apple Silicon Mac Mini and no rustc version or build flags are given.

## Use it when

- You run JSONata transformations from Rust, Python or C at volume
- Expressions are reused across many inputs, so compiling once pays off

## Skip it when

- You call from Python with large dicts on every evaluation; conversion can dominate unless data is pre-converted
- You need jsonata-js's async functions

## How it is fast

Expressions are compiled once to bytecode and evaluated over a pre-parsed value tree, without the JavaScript reference's tree-walking interpreter, promise-based evaluation and dynamic object allocation per step.

## What it costs

- No async evaluation

## Problems with the evidence

- First-party; the README's ~6x average refers to the Python binding, not the Rust engine
- Row units are not stated in the tables, only that columns share them
- No rustc version or Node flags given

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | **jsonata-js** | JavaScript | 2.3.2 | Reference implementation (Node.js v20.20.2) |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> **These numbers come from a dedicated, self-hosted Mac Mini (Apple Silicon), not a shared cloud CI runner**
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Simple Path | tiny | 3.497 | 4.634 | 0.716 | 16.860 | 1834.412 | 60.489 | **4.8x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Array Sum (10000 elements) | 10000 elements | 5.911 | 10.123 | 2.524 | 8.850 | 353.260 | 70.352 | **1.5x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Array Filtering (predicate) | 100 objects | 5.339 | 17.645 | 2.059 | 50.840 | 6758.392 | 107.343 | **9.5x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Filter by category | 100 products | 7.624 | 43.235 | 2.173 | 51.430 | 7468.418 | 314.993 | **6.7x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Complex transformation | 100 products | 15.242 | 24.649 | 8.637 | 84.320 | 9354.848 | 135.734 | **5.5x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Top rated products | 100 products | 1.619 | 9.447 | 1.058 | 37.180 | 4533.070 | 66.944 | **23.0x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Deep Nesting | **3.3x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> | Higher-Order Functions | **11.9x faster** |
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> Benchmarks run on 2026-12-08.
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/docs/performance.md)

> - **~6x faster on average** than the JavaScript reference implementation (V8), across all   benchmark categories
>
> — [github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9c…](https://github.com/txjmb/jsonata-core/blob/de7d472cc251f50237756768d617fe9cab83768d/README.md)

</details>
