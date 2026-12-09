# opentelemetry-prometheus-text-exporter

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Metrics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> OpenTelemetry metrics exporter that writes Prometheus text directly; 2.5x faster than opentelemetry-prometheus on 500 counter series in its one published run.

| | |
|---|---|
| **Beats** | opentelemetry-prometheus, the OpenTelemetry exporter that goes through the prometheus 0.14 crate's Registry and TextEncoder |
| **Claimed result** | 500 counter time series (25 metrics × 20 label sets): 243.40 µs vs 607.38 µs, or 2.0534 Melem/s vs 823.88 Kelem/s. The README claims ~2.5-3x faster with ~2.0-2.5 million time series per second. |
| **Workload** | Serializing 25 counter metrics × 20 label combinations (500 time series) to the Prometheus text format, written to a discarding writer |
| **Metric** | time per export (µs) and throughput (time series/s) |
| **Toolchain** | cargo bench --bench comparison (Criterion; rustc version not stated) |
| **Measured** | 2025-08 |
| **Last commit** | 2026-10-09 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add opentelemetry-prometheus-text-exporter |
| **Links** | [repository](https://github.com/sandhose/opentelemetry-prometheus-text-exporter) · [documentation](https://docs.rs/opentelemetry-prometheus-text-exporter) · [benchmark](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/benches/comparison.md) |

## Verdict

The one published comparison run serialized 500 counter time series in 243.40 µs against 607.38 µs for opentelemetry-prometheus (2.5x), matching the low end of the README's 2.5-3x claim; the 3x end and other metric types are not shown.

**Why tier C:** First-party; the comparison benchmark is public (benches/comparison.rs) and one example Criterion output is published, but no CPU, OS or rustc version.

## Use it when

- A service instrumented with OpenTelemetry exposes a Prometheus scrape endpoint with many series, and export cost shows up in profiles
- You want the Prometheus text format from OpenTelemetry without depending on the prometheus crate

## Skip it when

- You export over OTLP rather than through Prometheus scraping
- You need the protobuf exposition format or prometheus-crate integration that the existing exporter provides

## How it is fast

It streams OpenTelemetry metric data straight into the text exposition format in a single pass, borrowing names and labels with Cow<str>, instead of converting everything into a prometheus Registry of metric-family structs and then encoding them.

## What it costs

- Text exposition format only
- A small single-maintainer crate rather than part of opentelemetry-rust

## Problems with the evidence

- One example run, counters only, with no hardware stated; the 3x upper bound is not backed by published output
- The comparison measures serialization only, not collection or HTTP serving

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> - **High Performance**: ~2.5-3x faster than existing implementations with ~2.0-2.5 million time series per second throughput
>
> — [github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f…](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/README.md)

> - **Workload**: 25 metrics × 20 cardinality = 500 time series
>
> — [github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f…](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/benches/comparison.md)

> implementation_comparison/new_implementation                         time:   [242.84 µs 243.40 µs 245.63 µs]                         thrpt:  [2.0366 Melem/s 2.0534 Melem/s 2.0587 Melem/s] implementation_comparison/existing_implementation                         time:   [607.03 µs 607.38 µs 608.81 µs]                         thrpt:  [821.42 Kelem/s 823.88 Kelem/s 824.34 Kelem/s]
>
> — [github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f…](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/benches/comparison.md)

> - **Registry-based**: Uses Prometheus registry and text encoder
>
> — [github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f…](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/benches/comparison.md)

> # Compare against opentelemetry-prometheus cargo bench --bench comparison
>
> — [github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f…](https://github.com/sandhose/opentelemetry-prometheus-text-exporter/blob/69f480dd1f6d10c0bfd96cced079dd2b2cc79901/README.md)

</details>
