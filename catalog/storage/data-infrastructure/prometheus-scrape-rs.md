# scrape.rs (prometheus-expfmt and prometheus-relabel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Official Prometheus Rust crates for exposition decoding and relabeling; the project blog reports 35.8x faster vectorized relabeling and 8.1x faster decoding than Go.

| | |
|---|---|
| **Beats** | Go Prometheus's scrape path: exposition-format decoding in prometheus/common expfmt and relabeling in prometheus/prometheus model/relabel |
| **Claimed result** | Prometheus blog, November 2026: roughly 30x lower collector memory into Arrow batches, 8.1x faster decoding than Go expfmt, and 35.8x faster vectorized relabeling. |
| **Workload** | Scraping and relabeling prototypes: decoding Prometheus/OpenMetrics exposition payloads into Arrow batches and applying relabel rules; the post gives no payloads, series counts or relabel configurations. |
| **Metric** | decode and relabel speed; collector memory |
| **Toolchain** | Not stated in the post; the repository pins rustc 1.100.1 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target with std; expfmt and relabel are CPU-only crates, scrape-manager adds async HTTP and service discovery |
| **Install** | cargo add prometheus-expfmt prometheus-relabel |
| **Links** | [repository](https://github.com/prometheus/scrape.rs) · [documentation](https://docs.rs/prometheus-relabel) · [benchmark](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/) |

## Verdict

The 35.8x relabeling, 8.1x decoding and roughly 30x memory figures appear only as one sentence in a Prometheus blog post that links the pull requests holding the measurements; the repository has the benchmark harnesses but no results, hardware or payload sizes. The relabeling figure is for the crate's Stage 2 dictionary-vectorized path over columnar (Arrow) batches, a different execution model from Go's per-series relabeling, and all three crates are 0.1.0 and marked in progress.

**Why tier C:** First-party (the post is by Prometheus maintainers involved in the Prometheus.rs SIG); benchmark code is public and the repository pins rustc 1.100.1, but the post states no hardware, inputs, configurations or raw results.

## Use it when

- Building a Rust collector, validator or proxy that must parse Prometheus/OpenMetrics payloads or apply relabel_configs with Prometheus semantics
- Feeding scraped metrics into Arrow or DataFusion pipelines

## Skip it when

- You want a faster Prometheus server today: these are library crates, and the Prometheus team says Go Prometheus is not being replaced
- You need a stable API: every crate is 0.1.0 and listed as in progress

## How it is fast

Zero-copy streaming parsers decode Prometheus text, OpenMetrics and protobuf directly into Apache Arrow / OTAP record batches instead of building per-sample Go structs, and the relabel crate rewrites dictionary-encoded label columns, with fast paths for the default (.*) regex and single-capture $1 replacements and reused regex capture buffers.

## What it costs

- The columnar path brings in Arrow and the OTAP schema
- Go compatibility extends as far as the ported tests and the Go differential harness cover

## Problems with the evidence

- The measurements live in pull requests (scrape.rs#40, scrape.rs#13 and prombenchy#19) that the post links; nothing in the repository records the results
- The post gives no hardware, payload sizes or relabel rule sets
- Vectorized relabeling over Arrow dictionaries is not what a Go-shaped, per-series pipeline would get from swapping a library
- Distributed Prometheus.rs is an experiment under PROM-116 with no graduation plan

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> At the November 2026 Prometheus DevSummit
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> measured roughly 30x lower collector memory into Arrow batches
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> 8.1x faster decoding than Go expfmt
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> and 35.8x faster vectorized relabeling
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> No, Prometheus is not being rewritten in Rust next month, and Go prometheus/prometheus is not going anywhere.
>
> — [prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prome…](https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust/)

> Stage 1 `__name__` filter pushdown, and Stage 2 dictionary-vectorized relabeling and `honor_labels` resolution.
>
> — [github.com/prometheus/scrape.rs/blob/21c8faecf1682a212f9de219a16e98…](https://github.com/prometheus/scrape.rs/blob/21c8faecf1682a212f9de219a16e98d18a3be1d6/README.md)

> channel = "1.100.1"
>
> — [github.com/prometheus/scrape.rs/blob/21c8faecf1682a212f9de219a16e98…](https://github.com/prometheus/scrape.rs/blob/21c8faecf1682a212f9de219a16e98d18a3be1d6/rust-toolchain.toml)

</details>
