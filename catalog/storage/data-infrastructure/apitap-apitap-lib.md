# apitap (database-to-database ingestion engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (engine) with Python bindings` · `MIT` · 🟢 active

> Rust table-copy engine with a Python API; its checksum-validated runs beat ingestr 9-24x and dlt 35-130x, and still finish in a 256 MB container where those OOM.

| | |
|---|---|
| **Beats** | The Python/Go EL tools people reach for to copy tables between databases: ingestr (1.0.75 in the July 2026 runs, 1.1.82 tuned in the 0.69.1 run) and dlt's sql_database source (1.x, default sqlalchemy, pyarrow and connectorx backends); also Sling 1.6.9 and a `mysql --quick \| clickhouse-client` pipe |
| **Claimed result** | 10M rows x 15 columns, 16 vCPU / 4 GB per tool (July 2026): Postgres to Postgres 20.2 s vs dlt default 2 604 s, dlt+pyarrow 708 s, dlt+connectorx OOM-killed; Postgres to ClickHouse 9.9 s vs 1 893 s / 360 s; MySQL to ClickHouse 10.4 s vs 2 231 s; MySQL to Postgres 22.5 s vs 2 899 s. Against ingestr 1.0.75 at 8 vCPU / 4 GB: 21.2 s vs 509.2 s (24.0x) Postgres to Postgres and 10.7 s vs 95.0 s (8.9x) MySQL to ClickHouse. In a 0.5 vCPU / 256 MB container, MySQL to ClickHouse with 11,800,000 wide rows (apitap 0.69.1): 18.23 s and 82.5 MB peak, vs 249.81 s for mysql --quick \| clickhouse-client (13.71x), 384.59 s for memory-tuned ingestr 1.1.82 (21.10x), 1,038.90 s for tuned Sling (57.00x), and dlt+pyarrow landing 0 rows in 20 minutes |
| **Workload** | Full-table copies of a seeded 10M-row, 15-column table (and an 11.8M-row wide table, 4.86 GB as ClickHouse RowBinary) between Postgres, MySQL 8.0 and ClickHouse 24.8, each tool in its own Docker container with identical CPU/memory caps, timed inside the container around the transfer, with the destination validated against the source by a 15-column CRC32 digest or aggregate checksum before a time counts; the 0.69.1 runs are medians of 3 interleaved rounds. |
| **Metric** | wall time and peak memory (memory.peak) |
| **Hardware** | OVH Ubuntu VPS, 16 vCPU / 61 GB RAM, NVMe (CPU model not stated); tools capped per run at 16, 8, 2 or 0.5 vCPU |
| **OS** | Ubuntu (Docker containers, python:3.12-slim base) |
| **Toolchain** | apitap installed from its PyPI wheel (a PGO release build); rustc version not stated |
| **Measured** | 2026-07-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python wheel (pip install apitap); Linux containers are the measured target |
| **Install** | pip install apitap |
| **Links** | [repository](https://github.com/apitap/apitap-lib) · [benchmark](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md) |

## Verdict

Every number is first-party, but the margins are an order of magnitude, the harness is in the repository, rivals were run with their documented best (and memory-tuned) settings, every result is checksum-validated, and the write-ups record their own retractions and failed runs. On 10M-row copies at 16 vCPU apitap took 20.2 s Postgres to Postgres against 708 s for dlt with pyarrow and 2 604 s for dlt's default backend; at 0.5 vCPU / 256 MB it beat tuned ingestr 21x and a native mysql|clickhouse-client pipe 13.7x.

**Why tier A:** First-party, but the scripts, raw logs and per-run medians are published in benchmarks/, container caps, tool versions and tuning are stated, and the host is described (an OVH Ubuntu VPS, 16 vCPU / 61 GB, NVMe); the CPU model and rustc version are not given.

## Use it when

- Bulk-copying large tables between Postgres, MySQL, ClickHouse, BigQuery, Iceberg or Parquet on S3, where dlt or ingestr spend minutes moving Python objects
- Ingestion jobs that must run in small containers: the published runs finish 10M-row copies in 256 MB where ingestr's defaults and dlt OOM

## Skip it when

- You need the long tail of SaaS/API sources that dlt and ingestr connectors cover; apitap is built around database and lake endpoints
- Your pipeline already lives in an orchestrator built on dlt and the copy is not the bottleneck

## How it is fast

It streams the databases' own wire formats instead of materialising Python rows: binary COPY passthrough for Postgres to Postgres, a binary-row to RowBinary transcoder for MySQL to ClickHouse, and vectored chunked HTTP loads with recycled buffers. Tables are split into primary-key or ctid ranges and moved over several parallel pipes whose count is derived from the container's CPU and memory quota, so memory stays bounded and the work spreads across cores.

## What it costs

- A young engine (0.x releases) with its own type mapping; check the docs for how your column types are converted
- Gets its speed from database-specific binary paths, so a route without a native path (or with TLS on) is slower: 31.93 s with TLS vs 18.23 s without on the MySQL to ClickHouse run

## Problems with the evidence

- All runs are by the apitap authors on their own VPS; the CPU model is not stated and the rivals were configured by them (the write-ups list each rival's settings and default-vs-tuned results)
- The headline rival versions move between write-ups: ingestr 1.0.75 in July 2026, ingestr 1.1.82 in the 0.69.1 run; the dlt comparison was not rerun on the latest apitap
- The 16 vCPU 'big box' runs share the host with the databases, so they measure the whole system rather than the tool alone
- The 0.5 vCPU numbers are CPU-bound on every tool; the README says the gap is instructions per row, not parallelism

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> - Host: Ubuntu VPS (OVH), 16 vCPU / 61 GB, NVMe; otherwise-idle.
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md)

> | route | apitap (PyPI wheel) | dlt (default) | dlt + pyarrow | dlt + connectorx | |---|---|---|---|---| | Postgres → Postgres | **20.2 s** | 2 604 s (43 min) | 708 s | OOM-killed | | Postgres → ClickHouse | **9.9 s** | 1 893 s | 360 s | OOM-killed | | MySQL → ClickHouse | **10.4 s** | 2 231 s | failed (type inference) | OOM-killed | | MySQL → Postgres | **22.5 s** | 2 899 s (48 min) | failed (typ…
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md)

> | Postgres → Postgres | **21.2 s** (8 pipes) | 509.2 s | 24.0× |
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md)

> | MySQL → ClickHouse | **10.7 s** (16 pipes) | 95.0 s | 8.9× |
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md)

> ### vs dlt directly — default, pyarrow, and connectorx backends (2026-07-12)
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/benchmarks/README.md)

> | **apitap 0.69.1** (`?ssl-mode=disabled`, `pipes=8`, pure transfer `16.49 s` = `295.7 MB/s`) | **PASS 3/3, 15-col CRC32 exact** | **`18.23 s`** (`17.85 / 19.03 / 18.23`) | **`82.5 MB`** | **`1.00×`** | | **apitap 0.69.1** (default TLS negotiated, `pipes=8`, pure transfer `30.35 s`) | **PASS 3/3, 15-col CRC32 exact** | **`31.93 s`** (`31.93 / 33.14 / 31.08`) | **`76.8 MB`** | `1.75×` |
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/README.md)

> | `mysql 8.0 --quick \| clickhouse-client 24.8` (native C/C++ TSV pipe, 1-way fastest) | PASS 3/3 | `249.81 s` (`246.1 / 249.8 / 250.7`) | `131.6 MB` | `13.71×` slower | | `ingestr 1.1.82` (native Go, **tuned** `GOMEMLIMIT=185MiB`, `batch=16`; default OOMs in ~4 s 3/3) | PASS 3/3 | `384.59 s` (`383.4 / 384.6 / 388.8`) | `167.4 MB` | `21.10×` slower | | `Sling 1.6.9` (native Go, **tuned** `GOMEMLIM…
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/README.md)

> Cgroup: `--cpus=0.5 --memory=256m --memory-swap=256m`, `apitap 0.69.1` from PyPI, `n = 3` interleaved rounds, 15-column CRC32 digest verified. Source table: `11,800,000` rows × 15 wide columns (`4.86 GB` ClickHouse `RowBinary`, `5.04 GB` InnoDB).
>
> — [github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810…](https://github.com/apitap/apitap-lib/blob/510f0bfaeb813a3d0259eea1dae874810d620e07/README.md)

> Where it stands today (10M rows, 15 column types, every number checksum-validated against the source; full methodology in the repo):
>
> — [users.rust-lang.org/t/apitap-open-source-ingestion-engine-move-big-…](https://users.rust-lang.org/t/apitap-open-source-ingestion-engine-move-big-tables-fast-on-tiny-machines-rust-python-mit-contributors-welcome/141301)

</details>
