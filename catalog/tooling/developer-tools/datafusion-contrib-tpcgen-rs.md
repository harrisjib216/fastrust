# tpchgen-rs / tpchgen-cli (TPC-H data generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Byte-compatible Rust port of TPC-H dbgen that runs on all cores; SF=100 took 1:34 vs 17:00 for dbgen and 1:14 vs 17:48 for DuckDB's Parquet export.

| | |
|---|---|
| **Beats** | dbgen, the classic single-threaded C TPC-H generator (electrum/tpch-dbgen, default makefile flags), and DuckDB 1.2.1's TPC-H extension for Parquet |
| **Claimed result** | GCP c3-standard-22-lssd (22 vCPUs, Intel Sapphire Rapids), SF=100 TBL: dbgen 17:00.11 elapsed, tpchgen-cli 1:33.52 (10.9x), tpchgen-cli on one thread 8:41.84 (2.0x). SF=100 Parquet: tpchgen-cli 1:14.22 with 5382540 KB peak RSS, DuckDB 17:48.27 with 52574076 KB (14.4x); SF=1000 Parquet tpchgen-cli 10:26.26, where DuckDB needs 647GB of RAM. Blog: SF=100 in 72.23 seconds on a Macbook Air M3 with 16GB vs dbgen's 30 minutes (Actual Time: 30:35), 25x (ratios derived from page data) |
| **Workload** | Generating all eight TPC-H tables at scale factor 100 (about 107 GB of TBL, 38 GB of Parquet) and 1000 to local disk, as TBL text or Snappy-compressed Parquet |
| **Metric** | time (elapsed wall clock, one run per scale factor) and peak RSS |
| **Hardware** | GCP c3-standard-22-lssd (22 vCPUs, 88 GB RAM, Intel Sapphire Rapids) with 4 local SSDs in RAID 0 (about 815 MB/s); MacBook Air M3 with 16 GB for the blog headline |
| **OS** | Debian 12 (Linux 6.1.0-31-cloud-amd64) on GCP; macOS on the laptop |
| **Toolchain** | tpchgen-cli release build of March 2025 (rustc version not recorded); dbgen built with its default makefile (no -O); DuckDB v1.2.1 |
| **Measured** | 2025-03 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any Rust target (the tpchgen library has no dependencies); CLI via cargo install or pip install tpchgen-cli |
| **Install** | cargo install tpchgen-cli, or cargo add tpchgen / tpchgen-arrow |
| **Links** | [repository](https://github.com/datafusion-contrib/tpcgen-rs) · [documentation](https://docs.rs/tpchgen) · [benchmark](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/BENCHMARKS.md) |

## Verdict

On a 22-vCPU GCP machine, tpchgen-cli wrote SF=100 TBL files in 1:33.52 against 17:00.11 for dbgen (10.9x), and SF=100 Parquet in 1:14.22 against 17:48.27 for DuckDB (14.4x) with a tenth of the memory. Single-threaded it was still 2.0x faster than dbgen. The blog's 'over 20x' is the laptop figure (72.23 s vs dbgen's 30:35 on a MacBook Air M3).

**Why tier A:** First-party, but every generator's shell script and raw /usr/bin/time logs are in the repository, with the GCP machine type, CPU platform, kernel, disk setup and DuckDB version; the rustc version for those runs is not recorded.

## Use it when

- Creating TPC-H (or, with tpcdsgen, TPC-DS) data for database benchmarks at SF=100 and above on a laptop or CI machine
- You want Parquet directly, without DuckDB's memory needs (52 GB at SF=100) or a TBL-to-Parquet conversion step

## Skip it when

- Small scale factors (SF=1), where every generator takes seconds
- Audited TPC-H results that require the official TPC tooling

## How it is fast

The port keeps dbgen's random-number streams so output is byte-identical, but splits each table into parts that are generated in parallel on a bounded Tokio pool, avoids per-row allocation and virtual dispatch, and moves lookups from run time to load time; Parquet is written directly through arrow-rs instead of generating into a database and exporting. dbgen is single-threaded C, and DuckDB materializes the whole dataset in memory first.

## What it costs

- Uses all cores and up to several GB of RAM by default (bounded, unlike DuckDB's generator)
- A separate tool from the DuckDB or Spark generators you may already have

## Problems with the evidence

- One timed run per scale factor; logs are from March 2025 versions, and the blog reports later optimizations (32.6 s for SF=100 TBL on a MacBook Pro M3)
- At SF=100 tpchgen-cli is I/O-bound on the 815 MB/s RAID, so the ratio depends on the disk
- dbgen with -O3 was also measured; the headline comparison uses dbgen's default build
- The blog's 'over 20x' compares a MacBook Air run with dbgen's 30-minute laptop time; on the GCP machine the TBL ratio is 10.9x

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> * Machine type: c3-standard-22-lssd (22 vCPUs, 88 GB Memory) * CPU platform: Intel Sapphire Rapids
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/BENCHMARKS.md)

> The `/data` filesystem tops out around 815 MB/sec when writing:
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/BENCHMARKS.md)

> # v1.2.1 8e52ec4395
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/BENCHMARKS.md)

> a machine with at least 647GB of RAM.
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/BENCHMARKS.md)

> SF=100 958.77user 60.54system 17:00.11elapsed 99%CPU
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/tbl_dbgen.txt)

> SF=100 648.35user 76.50system 1:33.52elapsed 775%CPU
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/tbl_tpchgen.txt)

> SF=100 513.91user 58.14system 8:41.84elapsed 109%CPU
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/tbl_tpchgen_1.txt)

> SF=100 1276.55user 39.06system 1:14.22elapsed 1772%CPU (0avgtext+0avgdata 5382540maxresident)k
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/parquet_tpchgen.txt)

> SF=1000 11966.86user 364.15system 10:26.26elapsed 1968%CPU
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/parquet_tpchgen.txt)

> SF=100 3804.08user 127.47system 17:48.27elapsed 368%CPU (0avgtext+0avgdata 52574076maxresident)k
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/parquet_duckdb.txt)

> Linux aal-perf 6.1.0-31-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.128-1 (2025-02-07) x86_64 GNU/Linux
>
> — [github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a1476…](https://github.com/datafusion-contrib/tpcgen-rs/blob/7490bbd310cff0627a14762013582128d6b629e8/tpchgen-cli/benchmarks/tbl_dbgen.txt)

> It is now possible to create the TPC-H SF=100 dataset in 72.23 seconds (1.4 GB/s 😎) on a Macbook Air M3 with 16GB of memory, compared to the classic dbgen which takes 30 minutes
>
> — [datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/](https://datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/)

> Actual Time: 30:35
>
> — [datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/](https://datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/)

> a fully open TPC-H data generator over 20x faster than any other implementation we know of.
>
> — [datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/](https://datafusion.apache.org/blog/2025/04/10/fastest-tpch-generator/)

</details>
