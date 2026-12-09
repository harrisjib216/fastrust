# rekuiper (streaming SQL rule engine for edge IoT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust reimplementation of LF Edge eKuiper; on one core it held 100,000 msg/s with no loss where eKuiper dropped 95%, per its own harness.

| | |
|---|---|
| **Beats** | LF Edge eKuiper 2.4.1 (Go), the engine it reimplements, plus Telegraf 1.40.0, Redpanda Connect 4.109.0 and Apache Flink |
| **Claimed result** | Launch post, 500,000 JSON events filtered and projected: rekuiper 1.176 s (425,308 eps, 0 drops, ~8 MB) vs Apache Flink 2.144 s (233,209 eps, ~1,022 MB), Telegraf 8.194 s (61,019 eps), eKuiper 11.290 s (44,287 eps, 72,921 records dropped, 14.6%), Redpanda Connect 19.236 s (25,993 eps). Repository MQTT ladder, W1 telemetry filter on one core: at 50,000 msg/s eKuiper loses 40.8% and Redpanda Connect 37.6%; at 100,000 msg/s rekuiper 0.0% loss at 79.4% CPU and 4.6 MiB vs eKuiper 94.9% loss, Telegraf 32.5%, Redpanda Connect 67.4% |
| **Workload** | Single streaming-SQL rule (parse JSON telemetry, compute, filter, project) fed over MQTT at a fixed rate for 30 s or as a 500,000-record burst, each engine in a container limited to one CPU and 1 GiB |
| **Metric** | message loss, throughput (events/s), CPU and heap memory |
| **Hardware** | 12-core x86-64 host, engine pinned to one core (repository ladder); WSL2 Ubuntu x86_64 machine (launch post) |
| **OS** | Linux 6.x in Docker; WSL2 Ubuntu for the launch post |
| **Toolchain** | Release build (perf tests run with RUSTFLAGS="-C target-cpu=native"); rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux x86_64 and ARM edge gateways; single static binary |
| **Install** | Release binaries or container image; build with cargo |
| **Links** | [repository](https://github.com/ankur-paan/rekuiper) · [documentation](https://rekuiper.indramqtt.com) · [benchmark](https://github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8fc00ba128/docs/en_US/benchmarks/throughput.md) |

## Verdict

On one CPU core rekuiper kept up with MQTT rates where eKuiper, Telegraf and Redpanda Connect dropped messages (at 100,000 msg/s on the telemetry filter: 0% loss vs 94.9%, 32.5% and 67.4%), using a few MiB of heap. The launch post's 500k-record table ran on WSL2 with eKuiper losing 14.6% of records, and the project's own over-HTTP audit against eKuiper is marked provisional and on hold, so the size of the lead is first-party and partly unreviewed.

**Why tier C:** First-party. Harness, workloads and container limits are documented in the repository, but the host is only "12-core x86-64", the rustc version is not given, and the fairness audit against eKuiper is flagged provisional.

## Use it when

- Small gateways (one or two cores) running SQL rules over bursty MQTT telemetry
- You use eKuiper's REST API or manager UI and want a drop-in engine with a smaller footprint

## Skip it when

- You need a distributed cluster; rekuiper runs on one node
- Workloads needing eKuiper plugins or connectors it has not ported

## How it is fast

Rules run as Tokio actors over a lock-free in-memory stream bus with bounded sink queues, an in-memory catalog keeps disk off the hot path, and window aggregation is incremental, so there is no garbage-collector pause or unbounded channel to overflow under bursts.

## What it costs

- A reimplementation: SQL function and connector coverage follows eKuiper with a lag
- Single-node only

## Problems with the evidence

- The over-HTTP audit against eKuiper is marked provisional and on hold pending review
- The launch-post table ran under WSL2 and mixes engines with very different designs (Flink, Telegraf)
- Loss for the Go engines partly reflects their default channel and buffer sizes, which were not tuned
- All results are from the project's own harness on one host

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> | **Host System** | x86-64 Architecture | 12-core processor, Linux kernel 6.x | | **Engine Container** | `1.0 core / 1 GiB RAM` | `--cpuset-cpus=2 --cpus=1 --memory=1g --memory-swap=1g` |
>
> — [github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8…](https://github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8fc00ba128/docs/en_US/benchmarks/throughput.md)

> | Ingest Rate | rekuiper 0.500 | eKuiper 2.4.1 | Telegraf 1.40.0 | Redpanda Connect 4.109.0 |
>
> — [github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8…](https://github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8fc00ba128/docs/en_US/benchmarks/throughput.md)

> | **50,000 msg/s** | 0.0% / 57.4% / 4.4 MiB | **40.8% loss** / 99.3% / 15.4 MiB | 0.0% (+10s lag) / 99.3% / 96.5 MiB | **37.6% loss** / 99.4% / 69.9 MiB | | **100,000 msg/s** | 0.0% / 79.4% / 4.6 MiB | **94.9% loss** / 99.3% / 15.8 MiB | **32.5% loss** / 99.3% / 100.2 MiB | **67.4% loss** / 99.4% / 71.1 MiB |
>
> — [github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8…](https://github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8fc00ba128/docs/en_US/benchmarks/throughput.md)

> > PROVISIONAL (parent validation pending, 2026-09-12 HOLD): numbers below are > provisional sink-counter shortfall + burst throughput, NOT maximum sustainable > rate or proven loss.
>
> — [github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8…](https://github.com/ankur-paan/rekuiper/blob/f47ddcbc81228261a094153b55b09b8fc00ba128/BENCHMARK-AUDIT.md)

> we ran all engines head-to-head on the exact same Linux machine (WSL2 / Ubuntu x86_64) using an identical 500,000-record telemetry workload
>
> — [dev.to/ankurpaan/we-rewrote-lf-edge-ekuiper-in-rust-425k-eps-8mb-ra…](https://dev.to/ankurpaan/we-rewrote-lf-edge-ekuiper-in-rust-425k-eps-8mb-ram-13ms-boot-vs-flink-go-ekuiper-benthos-1o3p)

> rekuiper (0.421) Pure Rust 1.176 s 425,308 eps 0 (0.0%) ~8 MB Apache Flink Java / JVM 2.144 s 233,209 eps 0 (0.0%) ~1,022 MB Telegraf Go 8.194 s 61,019 eps 0 (0.0%) ~50 MB Upstream Go eKuiper Go 11.290 s 44,287 eps 72,921 (14.6%) ~45 MB Redpanda Connect Go 19.236 s 25,993 eps 0 (0.0%) ~38 MB
>
> — [dev.to/ankurpaan/we-rewrote-lf-edge-ekuiper-in-rust-425k-eps-8mb-ra…](https://dev.to/ankurpaan/we-rewrote-lf-edge-ekuiper-in-rust-425k-eps-8mb-ram-13ms-boot-vs-flink-go-ekuiper-benthos-1o3p)

</details>
