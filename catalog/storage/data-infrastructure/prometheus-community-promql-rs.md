# promql-rs (PromQL engine on DataFusion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Experimental PromQL engine compiling queries to DataFusion plans; the Prometheus blog reports 4.8-24x faster 100k-series range queries than Go Prometheus.

| | |
|---|---|
| **Beats** | Go Prometheus's PromQL engine (the promql package in prometheus/prometheus) |
| **Claimed result** | 4.8x to 24x faster than Go Prometheus on 100k-series range queries, while passing over 80% of upstream float promqltest checks (Prometheus blog, November 2026). |
| **Workload** | go_compare.rs mirrors upstream BenchmarkRangeQuery, BenchmarkJoinQuery and the group_left BenchmarkInfoFunction cases, and adds BenchmarkHighCardQuery at 1k, 10k and 100k series per metric; the quoted range is for the 100k-series range queries. |
| **Metric** | query time (benchfmt ns/op compared with benchstat) |
| **Toolchain** | Not stated in the post; the repository pins rustc 1.95.0 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target supported by Apache DataFusion |
| **Install** | Git dependency on the repository (promql-engine is not published on crates.io) |
| **Links** | [repository](https://github.com/prometheus-community/promql-rs) · [benchmark](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/) |

## Verdict

The 4.8x to 24x figure for 100k-series range queries comes from benchmarks that mirror upstream's promql/bench_test.go, but it is reported only as one sentence in a Prometheus blog post pointing at a pull request, with no hardware or per-query results. The engine is unfinished: it passes just over 80% of upstream float promqltest checks and its README says neither the engine nor the parser is complete, so a partial engine is being timed against a complete one.

**Why tier C:** First-party (Prometheus maintainers); the comparison harness (go_compare.rs, benchstat-compatible output) is public and the repository pins rustc 1.95.0, but the post gives no machine, query list or raw numbers.

## Use it when

- Building a Rust or columnar metrics backend that needs PromQL over Arrow data
- Experimenting with high-cardinality range queries where Go Prometheus's engine is the bottleneck

## Skip it when

- You need full PromQL compatibility: about a fifth of upstream float tests still fail
- You want a published, stable crate: it is not on crates.io

## How it is fast

PromQL is compiled into Apache DataFusion physical plans over Arrow batches supplied by a SeriesSource; range functions are evaluated one series at a time per partition, while DataFusion's vectorized, multi-partition operators run aggregations and binary operations, and prepared queries reuse the physical plan across executions.

## What it costs

- Pulls in DataFusion and Arrow
- Behaviour differs from Go wherever the conformance allowlist has gaps

## Problems with the evidence

- The speedup is only in the blog post and pull request promql-rs#85; the repository's benchmark docs explain how to compare but record no results
- No hardware, query list or per-query ratios are given, so it is unknown which queries sit at 4.8x and which at 24x
- The engine passes over 80% of float promqltest checks, so some queries Go answers are not supported

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> At the November 2026 Prometheus DevSummit
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> while running 4.8x to 24x faster than Go Prometheus on 100k-series range queries
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> already pass over 80% of upstream float
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> Neither the engine nor the parser is complete.
>
> — [github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e…](https://github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e856364fb707d0ce6e8b6/README.md)

> `promql/bench_test.go` (`BenchmarkRangeQuery`, `BenchmarkJoinQuery`, and the
>
> — [github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e…](https://github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e856364fb707d0ce6e8b6/promql-engine/benches/README.md)

> channel = "1.95.0"
>
> — [github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e…](https://github.com/prometheus-community/promql-rs/blob/114a71f4e7546f24de0e856364fb707d0ce6e8b6/rust-toolchain.toml)

</details>
