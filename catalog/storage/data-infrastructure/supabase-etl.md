# Supabase ETL (Postgres change data capture)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Postgres logical replication as a Rust library and replicator; an independent benchmark measured 26 ms tail latency and 13 MB against Debezium Server's 848 ms and 1.6 GB at 200 changes/s.

| | |
|---|---|
| **Beats** | Debezium Server 3.1.3.Final (JVM, one server per consumer with a batched HTTP sink); Debezium with Kafka Connect and Kafka, Sequin, and a raw pgoutput poller in the same runs |
| **Claimed result** | fanout_steady at 200 changes/s, four fast consumers, worst consumer's median rolling p99 and summed RSS peaks: Supabase ETL 26 ms and 13.0 MB; Debezium Server 848 ms and 1629.3 MB; Debezium + Kafka 961 ms and 1385.4 MB; raw pgoutput 70 ms and 59.7 MB; Sequin 33 ms and 595.2 MB. Mixed-speed consumers at 150 changes/s: Supabase ETL 273 ms and 13.5 MB; Debezium Server 1181 ms; raw pgoutput 267 ms; Sequin 33 ms. ETL README: 26 ms vs 848 ms, 13 MB vs 1,629 MB. About 33x lower tail latency and 125x less memory than Debezium Server in the steady run (derived from page data) |
| **Workload** | A load generator writes a verifiable change stream (70/25/5 insert/update/delete mix, 128-byte payloads, 20,000 keys) into one shared PostgreSQL 18.3 instance; each CDC system captures it from logical WAL and fans it out to harness-owned HTTP receivers that timestamp and verify every delivery. Steady scenario: four fast consumers at 200 changes/s for 15 minutes after a 2-minute warm-up; heterogeneous scenario: one fast, two normal and one slow consumer at 150 changes/s. The ETL arm is an in-repo Rust binary embedding the supabase/etl crate with a custom HTTP destination and an in-memory store. |
| **Metric** | latency (worst consumer's median rolling 30-second p99) and memory (summed peak RSS) |
| **Hardware** | 24-CPU x86_64 Linux host with 92 GiB RAM (CPU model not recorded); Postgres capped at 4 CPUs by the compose default |
| **OS** | Linux 6.18.21, Docker 29.3.1 |
| **Toolchain** | ETL at commit d206d66e; the repository now pins rustc 1.95.0 |
| **Measured** | 2026-07-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (replicator container images for AMD64 and ARM64); the library builds wherever Rust and a Postgres connection are available |
| **Install** | Embed the etl crates from the Git repository, or run the public.ecr.aws/supabase/etl-replicator image; no versioned release yet |
| **Links** | [repository](https://github.com/supabase/etl) · [documentation](https://supabase.github.io/etl/) · [benchmark](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md) |

## Verdict

In an independent CDC benchmark the ETL arm delivered changes to four fast consumers with a 26 ms tail latency against Debezium Server's 848 ms, using 13.0 MB of memory against 1629.3 MB. But the load was only 200 changes per second, each cell is a single directional run, Debezium's number includes its batched HTTP sink, and with mixed-speed consumers ETL's tail rose to 273 ms, level with the raw pgoutput poller and far behind Sequin's 33 ms. The memory gap is the robust result; the latency lead is over the JVM pipelines specifically.

**Why tier B:** Run and published by Hardbyte, who is not an ETL author (the repository discloses that he wrote a job queue benchmarked elsewhere in it); the harness, adapters, manifests and per-run summaries are public, but each cell is a single run and the CPU model is not recorded.

## Use it when

- Replicating Postgres changes to a warehouse, lakehouse or your own sink from Rust, where a JVM and Kafka would be the bulk of the footprint
- Many small pipelines (one slot per consumer) where per-pipeline memory decides cost

## Skip it when

- Consumers of mixed speed share a fan-out: in that run ETL's tail was 273 ms, the same as the raw poller, while Sequin's shared buffer held 33 ms
- You need a stable, versioned API: the README says releases are held while breaking changes are frequent
- You need Debezium's connector catalogue or Kafka's replay semantics

## How it is fast

It is a single native process that decodes the pgoutput stream directly and hands batches to a destination trait, with no JVM, Kafka Connect runtime or external broker; that keeps resident memory in the tens of megabytes and adds little queuing before delivery.

## What it costs

- Slot per consumer: a dead consumer retains WAL on the source until its slot is dropped (57.2 MB in the outage run, like Debezium Server)
- Pre-1.0 with frequent breaking changes

## Problems with the evidence

- One run per cell at 150 to 200 changes per second; throughput limits were not tested, and the report calls its cells directional with no confidence intervals
- Debezium Server used a batched HTTP sink, so part of its latency is batching configuration; the report says systems differ in runtime, batching, polling and topology
- The ETL arm is a harness binary with a custom HTTP destination and in-memory store, not the stock replicator
- Supabase's docs page itself notes differences may reflect configuration, workload and deployment choices rather than the tools alone

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Hardbyte tested four HTTP consumers at a target of 200 source changes per second. ETL ran at commit `d206d66e` with a custom HTTP destination and an in-memory store.
>
> — [github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc62…](https://github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc620f/README.md)

> | Median rolling p99 latency of the slowest consumer | 26 ms | 848 ms | | Summed peak resident memory | 13 MB | 1,629 MB |
>
> — [github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc62…](https://github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc620f/README.md)

> | Metric | Supabase ETL | Debezium Server 3.1.3.Final |
>
> — [github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc62…](https://github.com/supabase/etl/blob/c22ffc4ce2189c8d089e901baad1f79930bc620f/README.md)

> Workload: `events` mode, `4xfast`, target rate 200.0 operations/s.
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md)

> | `pgoutput-raw` | PASS | 70 ms | 200/s | 59.7 MB | | `debezium-server` | PASS | 848 ms | 203/s | 1629.3 MB | | `supabase-etl` | PASS | 26 ms | 200/s | 13.0 MB | | `sequin` | PASS | 33 ms | 200/s | 595.2 MB |
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md)

> | `debezium-kafka` | PASS | 961 ms | 203/s | 1385.4 MB |
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md)

> - Directional single-run cells at scaled durations; no confidence intervals.
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md)

> - Systems differ in capture runtime, batching, polling, and topology. The latency ordering is observational, not a causal estimate of insulation overhead.
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/REPORT.md)

> Workload: `events` mode, `1xfast,2xnormal,1xslow`, target rate 150.0 operations/s.
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-hetero/REPORT.md)

> | `pgoutput-raw` | PASS | 267 ms | 150/s | 58.8 MB | | `debezium-server` | PASS | 1181 ms | 152/s | 1727.5 MB | | `supabase-etl` | PASS | 273 ms | 150/s | 13.5 MB | | `sequin` | PASS | 33 ms | 150/s | 664.9 MB |
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-hetero/REPORT.md)

> | `debezium-server` | slot-per-consumer | N | one Debezium Server (JVM) per consumer, batched HTTP sink | | `supabase-etl` | slot-per-consumer | N | in-repo Rust binary embedding the [supabase/etl](https://github.com/supabase/etl) crate |
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/README.md)

> **Author bias:** this repo is owned by the author of [awa](https://github.com/hardbyte/awa), one of the job-queue systems benchmarked.
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/README.md)

> The compose default caps Postgres at 4 CPUs for repeatable laptop and CI runs
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/README.md)

> "started_at": "2026-07-22T02:35:38+00:00"
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/cdc-20260722T021356Z-dfe217/manifest.json)

> "kernel": "6.18.21"
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/cdc-20260722T021356Z-dfe217/manifest.json)

> "cpu_count": 24
>
> — [github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0…](https://github.com/hardbyte/postgresql-job-queue-benchmarking/blob/7b2919a0fd668a84efc68500ac94cfbfbd3b7356/results/cdc-sweep-long/cdc-20260722T021356Z-dfe217/manifest.json)

> Performance differences may also reflect configuration, workload, and deployment choices, rather than the CDC tools alone.
>
> — [supabase.github.io/etl/reference/benchmarks/](https://supabase.github.io/etl/reference/benchmarks/)

</details>
