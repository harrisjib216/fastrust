# Jetro (JSON query and transform engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust JSON query language with a planner that ran 24 cold queries about 7-14x faster than jaq and within 1.6x of hand-written serde_json code, in a single-run benchmark.

| | |
|---|---|
| **Beats** | jaq (the pure-Rust jq clone) called as a library; hand-written serde_json + iterator Rust and Go encoding/json also measured. jq itself is not measured |
| **Claimed result** | N = 8000 records (~3.9 MB), cold single runs, Rust (serde) vs Jetro vs Go vs jaq: active top-100 expensive-item revenue 8.65ms vs 13.18ms vs 51.59ms vs 97.49ms; flatmap+sort all-items 8.09ms vs 9.97ms vs 54.42ms vs 140.95ms; filter+map+sum 6.92ms vs 7.85ms vs 52.74ms vs 76.49ms; deep projection 8.07ms vs 12.83ms vs 56.10ms vs 180.21ms; filter+first 6.99ms vs 7.25ms vs 52.71ms vs 69.00ms; pagination 7.25ms vs 6.30ms vs 52.16ms vs 67.76ms |
| **Workload** | 24 query pipelines (filter, sort, flat-map, group, projection, aggregation) over a generated 8,000-record JSON document, each run once cold: parse input, compile query, execute, serialize output |
| **Metric** | wall time of one cold run per query (ms) |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-18 |
| **Platforms** | Any Rust target (library and CLI) |
| **Install** | cargo add jetro |
| **Links** | [repository](https://github.com/mitghi/jetro) · [documentation](https://docs.rs/jetro) · [benchmark](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md) |

## Verdict

On 24 cold single-run queries over an 8,000-record document Jetro takes 6.30 to 13.18 ms against 67.76 to 180.21 ms for jaq, roughly 7x to 14x faster (derived from page data), and stays within 1.6x of hand-written serde_json code. But each case is one unrepeated run, jaq is re-parsed and re-compiled together with its standard library on every call, which dominates its flat ~70 ms, and jq, the usual default, is not in the table.

**Why tier C:** First-party; the benchmark program is in the repository, but the README gives no hardware, OS or toolchain, and every number is a single cold run with no warmup or repetitions.

## Use it when

- Embedding user-written JSON queries or transformations in a Rust service
- Pipelines of filter, sort, take and projection where early exit and fused passes help

## Skip it when

- You need jq syntax or jq-compatible behaviour: Jetro has its own method-chain language
- You can write the query in Rust: hand-written serde_json code was faster in 23 of 24 cases

## How it is fast

Queries are parsed into a method-chain plan that a small optimiser fuses (filter/map/take chains, early exits for first and take) and executes directly over the parsed document, instead of jq-style generator interpretation.

## What it costs

- A new query language to learn instead of jq or JSONPath

## Problems with the evidence

- Single cold run per case, no warmup or repetitions, no hardware or toolchain stated
- jaq's flat ~70 ms floor reflects parsing and compiling its standard library on every call in this harness, not per-query evaluation cost
- jq (the C tool) is not compared
- Maintainer-written benchmark and queries
- Benchmark date inferred from the commit that added the table (2026-05-11)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Four engines are compared on the same input (`N = 8000` records, ~3.9 MB):
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | **jaq** | Pure-Rust `jq` clone (compile + interpret per call). |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | Case | Rust | **Jetro** | Go | [Jaq](https://github.com/01mf02/jaq) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | active top-100 expensive-item revenue | 8.65ms | **13.18ms (1.52x)** | 51.59ms (5.97x) | 97.49ms (11.28x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | flatmap+sort all-items+take+project | 8.09ms | **9.97ms (1.23x)** | 54.42ms (6.73x) | 140.95ms (17.43x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | filter+map+sum | 6.92ms | **7.85ms (1.14x)** | 52.74ms (7.62x) | 76.49ms (11.06x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | map (deep projection) | 8.07ms | **12.83ms (1.59x)** | 56.10ms (6.95x) | 180.21ms (22.33x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | filter+first | 6.99ms | **7.25ms (1.04x)** | 52.71ms (7.54x) | 69.00ms (9.87x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> | skip+take+map (pagination) | 7.25ms | **6.30ms (0.87x)** | 52.16ms (7.20x) | 67.76ms (9.35x) |
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> The repository ships a cold-start benchmark that runs each query end-to-end (parse + execute + serialize), similar to embedded usage.
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/README.md)

> // Each engine starts fresh per query: parse + compile + execute + serialize.
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/jetro-core/examples/bench_cold.rs)

> // No warmup. No iterations. Measures total startup + eval cost.
>
> — [github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd92…](https://github.com/mitghi/jetro/blob/7d64a0c79415957221a0c56d63cefa843dbd923e/jetro-core/examples/bench_cold.rs)

</details>
