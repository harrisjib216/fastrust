# Latte (CQL load generator for Apache Cassandra)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Database load and stress testing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Cassandra/ScyllaDB load generator in Rust; on the author's 10M-row insert it used about 12x less CPU and 71x less memory than NoSQLBench.

| | |
|---|---|
| **Beats** | cassandra-stress (bundled with Apache Cassandra) and NoSQLBench 4.15.66, the Java load generators for Cassandra |
| **Claimed result** | Insert 10M rows: CPU time (total) 64.54 s vs NoSQLBench 784.63 s and cassandra-stress 364.20 s (about 12x and 5.6x); peak memory 12.5 MB vs 893.7 MB and 2,657.7 MB (about 71x and 213x); wall clock 71.69 s vs 231.98 s and 128.78 s (about 3.2x and 1.8x); context switches 30,819 vs 10,370,305 and 14,172,252 (ratios derived from page data). README: "About 10x better CPU efficiency than NoSQLBench", "About 50x-100x lower memory footprint" |
| **Workload** | Insert 10 million rows into an empty single-column table (bigint primary key) with prepared statements, 256 requests in flight (Latte on 1 thread, the Java tools on 256 threads), against a single local Cassandra node with default settings |
| **Metric** | Client CPU time, peak memory, wall-clock time, page faults and context switches from /usr/bin/time -v |
| **Hardware** | Intel Xeon E3-1505M v6 @ 3.00GHz (4 cores), turbo boost disabled, hyperthreading enabled, 32 GB RAM; Cassandra on the same machine |
| **OS** | Ubuntu 21.10, kernel 5.13.0-22-generic |
| **Toolchain** | Latte 0.10.0, NoSQLBench 4.15.66, DataStax fork of Apache Cassandra 4.0.1-SNAPSHOT |
| **Measured** | 2021-12 |
| **Last commit** | 2025-08-18 |
| **Platforms** | Linux, macOS and Windows (built with cargo) |
| **Install** | cargo install latte-cli |
| **Links** | [repository](https://github.com/pkolaczk/latte) · [documentation](https://docs.rs/crate/latte-cli/latest) · [benchmark](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md) |

## Verdict

The README's headline claims hold on the author's published run: inserting 10 million rows into a local Cassandra 4.0.1 node, Latte 0.10.0 used 64.54 s of CPU against 784.63 s for NoSQLBench (about 12x, matching 'about 10x') and 364.20 s for cassandra-stress (about 5.6x), peaked at 12.5 MB of memory against 893.7 MB and 2,657.7 MB (about 71x and 213x, against the claimed 50x-100x), and finished in 71.69 s against 231.98 s and 128.78 s (derived from page data). It is one run on one 4-core laptop from December 2021 with the database on the same machine, so the wall-clock gap partly reflects how much CPU each client took away from Cassandra; the client-side resource figures are the robust part.

**Why tier A:** The benchmark document gives the three workload definitions, the exact commands, the tool and database versions, the CPU model with turbo and hyperthreading settings, the OS and kernel, and measures everything with /usr/bin/time -v; anyone can rerun it. It is first-party and a single run, and no rustc version is given.

## Use it when

- You benchmark Cassandra or ScyllaDB and the load generator's own CPU or memory is limiting how hard a few client machines can push the cluster
- You want short exploratory runs that are accurate from the first second, without JVM warmup
- You are comfortable writing workloads as small Rune (Rust-like) scripts

## Skip it when

- Your existing test plans are cassandra-stress YAML profiles or NoSQLBench activities and you need their built-in data generators and reporting
- You test a database other than Cassandra-compatible ones: Latte only speaks CQL

## How it is fast

Latte runs workloads as async Rune scripts on Tokio over the ScyllaDB Rust driver, so a single thread keeps hundreds of requests in flight. The Java tools reach the same concurrency with hundreds of OS threads on the JVM, which shows up as millions of context switches, hundreds of thousands of page faults and gigabytes of heap. There is no JIT warmup and no garbage-collection pause in the client.

## What it costs

- Workloads are Rune scripts rather than declarative profiles, which is more flexible but means writing code
- CQL only (Cassandra, ScyllaDB, DataStax Enterprise)

## Problems with the evidence

- One run of one workload (single-column inserts) by Latte's author in December 2021; the document has not been updated since, and Latte is now at 0.29 and NoSQLBench at 5.x
- Cassandra ran on the same 4-core machine as the load generator, so the wall-clock times mix client efficiency with how much CPU each client took from the server
- Latte ran on one thread while the Java tools used 256 threads for the same 256 in-flight requests; that is how each tool is normally configured, but it is not a like-for-like threading setup
- NoSQLBench was run with --log-histostats, which adds some histogram logging work, and cassandra-stress wrote unlogged batches of one partition
- The 'about 10x' and '50x-100x' README figures come from this single comparison; the cassandra-stress memory ratio (about 213x) exceeds the stated range

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Latte outperforms other benchmarking tools for Apache Cassandra by a wide margin.
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/README.md)

> About 10x better CPU efficiency than NoSQLBench.
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/README.md)

> About 50x-100x lower memory footprint than Java-based tools.
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/README.md)

> Latte version: 0.10.0
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> NoSQLBench version: 4.15.66
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> DataStax fork of Apache Cassandra version 4.0.1-SNAPSHOT, single local node, default settings
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Ubuntu 21.10, kernel 5.13.0-22-generic
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Intel Intel(R) Xeon(R) CPU E3-1505M v6 @ 3.00GHz (4 cores)
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Insert 10 million rows to an empty single-column table in Cassandra 4.0.1.
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> latte run write.rn -p 256 -d 10000000
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Threads | 1 | 256 | 256
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Wall clock time | 71.69 s | 231.98 s | 128.78 s
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> CPU time (total) | 64.54 s | 784.63 s | 364.20 s
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Peak memory | 12.5 MB | 893.7 MB | 2,657.7 MB
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

> Context switches | 30,819 | 10,370,305 | 14,172,252
>
> — [github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c…](https://github.com/pkolaczk/latte/blob/0eb287f5a67fafc364a2922e0b70e6ca636c6871/BENCHMARKS.md)

</details>
