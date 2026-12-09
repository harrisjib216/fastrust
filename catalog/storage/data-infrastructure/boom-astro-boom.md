# BOOM (Rust astronomical alert broker for ZTF and Rubin/LSST streams)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust alert broker for ZTF and Rubin/LSST; about 7x the throughput of the team's Python broker Kowalski on the same night of alerts, with 1 GB vs 13 GB of worker memory.

| | |
|---|---|
| **Beats** | Kowalski, the Python alert broker the same group ran in production for ZTF for seven years, on the same alerts, filters, pre-loaded MongoDB and machine |
| **Claimed result** | Throughput about 7x Kowalski's with feature parity; worker memory at most 1 GB vs Kowalski's 13 GB with 8 workers; handles the Rubin alert rate with as few as 10 worker processes |
| **Workload** | Replay of the 2025-03-11 ZTF night (29,142 alerts over 105 exposures): ingestion, cross-match against the NED LVS catalog, ML classifier enrichment and 25 representative filters, with MongoDB pre-loaded with all prior object history; throughput measured over a range of worker counts. |
| **Metric** | throughput (alerts processed per second) |
| **Hardware** | AMD EPYC 7002-series, 2.9 GHz, 32 cores/64 threads, 128 GB DDR4-2933; 7200 RPM HDD; CPU-only ML inference |
| **Measured** | 2025 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS, with Docker for Kafka, Valkey and MongoDB; ONNX Runtime for classifiers |
| **Install** | Build from source with cargo; services via docker compose |
| **Links** | [repository](https://github.com/boom-astro/boom) · [benchmark](https://arxiv.org/html/2511.00164v2) |

## Verdict

The authors replayed one full ZTF night (29,142 alerts) through both brokers with the same cross-matching, ML enrichment and 25 filters, against a database pre-loaded with every object's history, and varied the worker count. BOOM reached about 7x Kowalski's throughput with feature parity, scaled better with more workers, and used at most 1 GB of worker memory against Kowalski's 13 GB at 8 workers. The comparison is a rewrite of the team's own Python system rather than of an independent broker, and per-worker-count throughputs are only in a figure.

**Why tier C:** First-party, comparing against the authors' own previous broker. The machine, disk and dataset are described and the code and datasets are public, but the throughput curve is only plotted and software versions are not given.

## Use it when

- Running a survey alert broker that must keep up with Rubin/LSST rates on modest hardware
- Joint filtering across several alert streams

## Skip it when

- Your filters and models are maintained by astronomers in Python and throughput is not a bottleneck
- Small-scale or one-off alert analysis

## How it is fast

Separate asynchronous Rust worker pools for ingestion, enrichment and filtering pass alert IDs through Valkey queues and batch work against MongoDB, with ML models run through ONNX Runtime in-process, instead of Python workers that pay interpreter and per-object overhead.

## What it costs

- Requires Kafka, Valkey and MongoDB services
- Filters and enrichment code are harder for Python-first astronomers to contribute to

## Problems with the evidence

- First-party comparison with the authors' own previous Python broker
- The 7x figure is stated in the abstract; per-configuration throughputs are only plotted
- Memory figures exclude Kafka, MongoDB and Valkey

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> With this system, we demonstrate feature parity with the existing ZTF system with a throughput ∼ 7 × \sim 7\times higher.
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> One night of ZTF alerts (2025-03-11) was ingested, cross-matched against the NED LVS catalog, enriched with the ML models scores and features listed in section II.4.2 , and finally filtered against 25 representative filters. Kowalski was also run for the same scenario with varying worker process counts for comparison.
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> The selected night consists of 29,142 alerts total, observed across 105 exposures for a total of 70 unique ZTF fields.
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> Overall, this shows that BOOM will make better use of available computing power, and is able to handle the Rubin alert stream with as little as 10 worker processes.
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> memory footprint is also greatly reduced, using a maximum of 1 GB compared to Kowalski ’s 13 GB for the case with 8 workers
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> The machine used for throughput testing has a 2.9 GHz AMD EPYC 7002 processor with 32 cores, 64 threads, and 128 GB of 2933 MHz DDR4 memory.
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> one of the main differences between BOOM and Kowalski —and most other alert brokers—is moving away from Python and instead writing the project in Rust
>
> — [arxiv.org/html/2511.00164v2](https://arxiv.org/html/2511.00164v2)

> BOOM is an alert broker. What sets it apart from other alert brokers is that it is written to be modular, scalable, and performant.
>
> — [github.com/boom-astro/boom/blob/e742f3a49f0b25cf9b1f08b3c01741ec465…](https://github.com/boom-astro/boom/blob/e742f3a49f0b25cf9b1f08b3c01741ec465f5d68/README.md)

</details>
