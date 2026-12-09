# EsMetrics (VictoriaMetrics single-node rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A from-scratch Rust VictoriaMetrics single-node that answers TSBS queries byte-for-byte identically and beats the Go release on ingest, every query type, CPU time and memory.

| | |
|---|---|
| **Beats** | VictoriaMetrics single-node v1.146.0 (Go), the official release binaries |
| **Claimed result** | TSBS cpu-only, scale 100, medians of 3 paired rounds. Linux (4 cores): ingest 3.73M vs 5.00M metrics/s (+34%); mean query latency -14% (cpu-max-all-8) to -67% (single-groupby-1-1-12); double-groupby-all 65.63/67.10 ms vs 48.33/48.61 ms med/mean. Windows 11 (8 logical CPUs): ingest 2.95M vs 5.12M (+74%); mean latency -48% to -82%; double-groupby-all 87.26/98.01 ms vs 40.81/41.43 ms. CPU seconds for the same work: Linux load 7.8 vs 4.6 (-41%), 10,000 queries 128 vs 78 (-39%); Windows 339 vs 135 (-60%). Lifetime peak memory 749 vs 633 MiB on Linux (-15%), 911 vs 535 MiB on Windows (-41%). README headline: +43-66% ingestion, 20-82% lower query latency |
| **Workload** | Timescale's TSBS cpu-only use case at scale 100 (8.64M metrics over one simulated day), Influx line-protocol ingest with 4 workers, then 1,000 queries of each of the 10 devops query types, against each server on fresh storage. |
| **Metric** | ingest throughput, query latency, CPU time, peak memory |
| **Hardware** | Linux x86_64, 4 cores, 30 GiB RAM (CPU model not stated); physical Windows 11 host (build 26100), 8 logical CPUs, 32 GiB RAM |
| **OS** | Linux; Windows 11 |
| **Toolchain** | cargo build --release (lto = "fat"); MSVC build on Windows; rust-version 1.85, exact rustc not stated |
| **Measured** | 2026-07-06 |
| **Last commit** | 2026-07-15 |
| **Platforms** | Linux and Windows (static binaries) |
| **Install** | Release binaries, or cargo build --release from source |
| **Links** | [repository](https://github.com/softalink/esmetrics) · [benchmark](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md) |

## Verdict

In TSBS cpu-only at scale 100, run back to back against the official binaries, the Rust port ingests 34-74% faster and has lower mean latency on all ten query types on Linux and on a physical Windows host, with byte-identical query answers and less CPU time for the same work; the published headline range (+43-66%) drifts between documents and the comparison covers one workload family on two machines.

**Why tier A:** First-party, but the TSBS harness scripts and raw per-round results for every run are committed, rounds are paired back to back against the upstream release binaries, the Windows host is described, and the release profile (lto = fat) is in Cargo.toml; the Linux CPU model and rustc version are not stated.

## Use it when

- Single-node VictoriaMetrics deployments fed by Influx line protocol and queried through the Prometheus API
- Windows hosts, where the measured gap is largest

## Skip it when

- You need clustering, vmagent/vmalert or other parts of the VictoriaMetrics toolchain it does not implement
- You want the upstream project's support, release cadence and long production history

## How it is fast

A zero-copy Influx parser and allocation-free ingest path, per-CPU parallel block unpacking for queries, a sharded cache of decoded blocks that upstream re-decodes on every query, SWAR varint decoding, k-way merging of overlapping blocks, and mimalloc as the global allocator (which alone took one Windows query from 748 ms to 81 ms).

## What it costs

- Deliberate deviations from the faithful port (a decoded-block cache) trade memory for query speed
- A young reimplementation maintained by one company, not the upstream team

## Problems with the evidence

- One workload family (TSBS cpu-only, scale 100) on two machines; first-party measurements
- The headline numbers differ between documents: +43-66% ingest in the README intro, +34%/+74% in its tables, +38%/+50% in the results README
- Windows max latencies are higher than Go on two query types (single-sample tail outliers per the authors), and sub-millisecond Windows readings are limited by a ~0.5 ms client clock
- A port of v1.146.0: later upstream releases are not tracked by this comparison

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> - ⚡ **+43-66% ingestion throughput** and **20-82% lower query latency** than   Go VictoriaMetrics on the same hardware
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> (TSBS `cpu-only`, scale 100, 8.64M metrics, medians of 3 paired back-to-back rounds against the official v1.146.0 release binaries; current code as of 2026-07-06):
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | ingest (metrics/sec) | 3.73M | 5.00M | **+34%** |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | single-groupby-1-1-12 | 0.69/0.78/2.52 | 0.22/0.26/1.19 | −67% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | cpu-max-all-8 | 4.26/4.51/11.64 | 3.64/3.89/12.21 | −14% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | double-groupby-all | 65.63/67.10/135.56 | 48.33/48.61/89.06 | −28% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> Physical Windows 11 host (build 26100), 8 logical CPUs, 32 GiB RAM; both servers as native Windows binaries, TSBS clients local to the host.
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | ingest (metrics/sec) | 2.95M | 5.12M | **+74%** |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | single-groupby-1-1-1 | 0.52/0.50/4.30 | 0.00/0.26/7.26 | −48% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | single-groupby-5-8-1 | 3.44/3.58/8.04 | 0.57/0.65/2.09 | −82% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> | double-groupby-all | 87.26/98.01/145.62 | 40.81/41.43/75.04 | −58% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/README.md)

> Environment: Linux x86_64, 4 cores, 30 GiB RAM. TSBS cpu-only, scale=100, 1 day @ 10s interval (8.64M metrics / 864k rows), 1000 queries/type, 4 workers, batch-size 10000, dataset seed 123.
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> Load: Go **3.63M** metrics/sec → Rust **4.99M** metrics/sec (**+38%**)
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> Load: Go **2.99M** → Rust **4.49M** metrics/sec (**+50%**)
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> | Linux: lifetime peak (VmHWM) | 749 MiB | 633 MiB | **−15%** |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> | Windows: lifetime peak working set | 911 MiB | 535 MiB | **−41%** |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> | Linux: load 8.64M metrics | 7.8 | 4.6 | −41% | | Linux: 10,000 queries | 128 | 78 | −39% |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> | Windows: 10,000 queries | 339 | 135 | **−60%** |
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/benchmarks/results/README.md)

> lto = "fat"
>
> — [github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f…](https://github.com/softalink/esmetrics/blob/bad4bf9f119958261d178816825b81f70bc9d072/Cargo.toml)

> One line — #[global_allocator] static GLOBAL: MiMalloc — took that query from 748ms to 81ms.
>
> — [dev.to/softalink/we-rewrote-victoriametrics-in-rust-it-now-beats-th…](https://dev.to/softalink/we-rewrote-victoriametrics-in-rust-it-now-beats-the-original-on-every-benchmark-metric-2g62)

</details>
