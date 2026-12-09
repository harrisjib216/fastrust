# MorletDB (PostgreSQL extension for waveform recordings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (pgrx PostgreSQL extension)` · `Apache-2.0` · 🟢 active

> PostgreSQL extension for high-rate waveforms: 15x faster ingest and 5x faster long reads than TimescaleDB, in a fifth of its compressed size.

| | |
|---|---|
| **Beats** | TimescaleDB 2.31 on PostgreSQL 17 (hypertables, rowstore and compressed columnstore); InfluxDB 3 Core and QuestDB 10.1 as separate time-series databases |
| **Claimed result** | vs TimescaleDB 2.31: ingestion 13.8 M samples/s vs 0.90 M (15× faster), long exact read 8.2 vs 40.5 ms p50 (5.0×), interval statistics 3.9× faster, data on disk 161 MiB vs 815 MiB compressed; vs QuestDB 10.1: 1.6× faster ingest (8 writers), 3.0× faster reads; vs InfluxDB 3 Core: 15× faster ingest, 26× faster interval statistics |
| **Workload** | Load and query the Paderborn bearing dataset (124 acquisitions at 64 kHz, 4 kHz and 1 Hz; 101.6 million samples) in identical containers: ingestion, exact interval reads, interval statistics, concurrent reads, disk and memory. |
| **Metric** | ingestion rate, read latency (p50/p95), disk size, memory |
| **Hardware** | Apple M5 Max, 8 CPUs and 16 GB per database container |
| **OS** | macOS (Linux containers) |
| **Toolchain** | MorletDB 0.3.6-alpha.1; TimescaleDB 2.31.0 on PostgreSQL 17.11 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | PostgreSQL on Linux and macOS; Docker; Raspberry Pi |
| **Install** | docker run the morletdb image, or build pg_morlet with cargo-pgrx |
| **Links** | [repository](https://github.com/merkhet-io/morletdb) · [documentation](https://morletdb.com) · [benchmark](https://morletdb.com/benchmarks.html) |

## Verdict

On 101.6 million vibration and motor-current samples, MorletDB ingested 13.8 M samples/s against 0.90 M for TimescaleDB (about 15x, before TimescaleDB's 27 s compression), read long intervals 5.0x faster and stored a fifth of TimescaleDB's compressed size, with every sample read back bit for bit. Against QuestDB the gaps are smaller (1.55-1.6x ingest, 3.0x reads). Part of TimescaleDB's read time is its client turning one row per sample into Python objects.

**Why tier A:** Protocols frozen before measuring and published with rerun instructions, stated machine (Apple M5 Max, 8 CPUs, 16 GB per database container) and every database version; first-party, one dataset on one machine.

## Use it when

- Storing vibration, current or acoustic recordings at kHz rates inside PostgreSQL
- Exact interval reads and interval statistics over long recordings

## Skip it when

- Row-per-reading metrics and dashboards: keep TimescaleDB or InfluxDB for those
- Float signals without a value grid, which compress less well

## How it is fast

Stores recordings as sample-rate-aware chunks coded on the signal's value grid with per-chunk summaries, so interval reads return one array and statistics come from summaries, instead of one timestamped row per sample.

## What it costs

- A specialised store for recordings, not general time-series rows

## Problems with the evidence

- First-party; one dataset, one machine
- TimescaleDB read times include per-row Python object conversion in its client
- Alpha releases (0.3.x)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | | vs QuestDB 10.1 | vs TimescaleDB 2.31 | vs InfluxDB 3 Core |
>
> — [github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e…](https://github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e1e41fcf81/README.md)

> | Ingestion | 1.6× faster (8 writers) | 15× faster | 15× faster (one connection) |
>
> — [github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e…](https://github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e1e41fcf81/README.md)

> | Reads | 3.0× faster (three channels × 64,000 samples) | 5.0× faster (long exact read) | 4.3× faster (long exact read) |
>
> — [github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e…](https://github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e1e41fcf81/README.md)

> | Interval statistics | 5.4× faster | 3.9× faster | 26× faster |
>
> — [github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e…](https://github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e1e41fcf81/README.md)

> The same 101.6 million samples of bearing vibration and motor current, loaded into each database on the same machine, read back bit for bit.
>
> — [github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e…](https://github.com/merkhet-io/morletdb/blob/7f5c2b7b4945729b5fce6776ba93f7e1e41fcf81/README.md)

> Machine Apple M5 Max, 8 CPUs · 16 GB per database Versions MorletDB 0.3.6-alpha.1 (SQL 0.3.4) · TimescaleDB 2.31.0 on PostgreSQL 17.11
>
> — [morletdb.com/benchmarks.html](https://morletdb.com/benchmarks.html)

> Measure MorletDB TimescaleDB 2.31 Result Data on disk 161 MiB whole database (sample data alone: 149 MiB) 815 MiB compressed (columnstore)
>
> — [morletdb.com/benchmarks.html](https://morletdb.com/benchmarks.html)

> Long exact read, 128,000 samples 8.2 / 11.4 ms 40.5 / 52.7 ms 5.0× faster at p50, 4.6× at p95
>
> — [morletdb.com/benchmarks.html](https://morletdb.com/benchmarks.html)

> Ingestion, one client connection 13.8 M samples/s 0.90 M samples/s, then 27 s to compress about 15× faster
>
> — [morletdb.com/benchmarks.html](https://morletdb.com/benchmarks.html)

> Part of its read time is the client converting one row per sample to Python objects, where MorletDB returns an interval as one value.
>
> — [morletdb.com/benchmarks.html](https://morletdb.com/benchmarks.html)

</details>
