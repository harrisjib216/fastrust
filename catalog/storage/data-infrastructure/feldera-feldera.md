# Feldera (incremental SQL engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (engine and runtime); the SQL compiler that turns SQL into Rust is Java` · `MIT OR Apache-2.0` · 🟢 active

> Rust engine that keeps SQL views up to date incrementally; its 2024 Nexmark run beat Flink 1.15 on 18 of 19 queries, 2.2x by geometric mean and up to 6.2x.

| | |
|---|---|
| **Beats** | Apache Flink 1.15 running the upstream Nexmark suite (8 task managers with 2 cores each, Flink's recommended settings) on the same machine |
| **Claimed result** | "Feldera is up to 6.2× faster than Flink and, in most cases, uses less memory and CPU time"; "a geometric mean of 2.2×" in memory, q7 "6.2× faster", q16 and q20 "about 4.5× faster", q0 and other simple queries "about 1.5× faster". Per query: q7 1,940,000 events/s vs Flink 312,000; q16 1,040,000 vs 220,000; q0 3,890,000 vs 2,550,000. q13 is the exception at 0.80x of Flink in memory and 0.19x with storage. Memory: "between 0.03× and 2.6× as much memory" as Flink, "geometric mean of 0.24×"; CPU time "between 0.2× and 2.3×", geometric mean 0.8×. Feldera ahead on 18 of 19 queries (derived from page data). |
| **Workload** | Nexmark q0-q22 except q6, q10, q11 and q21 (19 queries) over 100 million events from each system's built-in generator (no Kafka), streaming; Feldera as one process with 16 worker threads, with storage off (state in RAM) and on (state spilled to SSD). |
| **Metric** | throughput (events per second), peak RSS and total CPU-seconds |
| **Hardware** | AMD Threadripper 3990X (64 cores, 128 threads), 256 GB RAM |
| **OS** | Fedora 40 |
| **Toolchain** | Feldera version not stated (Nexmark in SQL); Flink 1.15 Docker image with the Nexmark Java build |
| **Measured** | 2024-09-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS; Docker image of the pipeline manager, or the dbsp crate for writing circuits directly in Rust |
| **Install** | docker run -p 8080:8080 --tty --rm -it images.feldera.com/feldera/pipeline-manager:latest, or cargo add dbsp (0.395.0) for the Rust library |
| **Links** | [repository](https://github.com/feldera/feldera) · [documentation](https://docs.feldera.com/) · [benchmark](https://www.feldera.com/blog/nexmark-vs-flink) |

## Verdict

Feldera's own September 2024 Nexmark run supports the direction: with 16 workers it beat Flink on 18 of 19 queries, by a geometric mean of 2.2x and up to 6.2x (q7), and used less memory on most queries. But it is a single first-party run against Flink 1.15, a 2022 release that was already five minor versions old when it was published, with no Feldera version stated; q13 was slower in memory and 5x slower with storage, and CPU time was higher than Flink's on the simple queries.

**Why tier C:** First-party. The comparison scripts and Flink Docker setup are public in the repository and the machine and OS are stated, but the post gives no Feldera version or build, and nobody else has published a Feldera-vs-Flink Nexmark run.

## Use it when

- You maintain SQL views (joins, aggregates, windows) over streams or changing tables and want them updated incrementally with strong consistency
- Your Flink jobs keep moderate state and look like Nexmark's joins and distinct aggregations (q7, q16, q20), where the run showed 4.5x-6x

## Skip it when

- Your queries resemble q13 (a join against a large side input), where Feldera was slower than Flink and storage cost a further 4x
- You need Flink's DataStream API, session windows or its connector ecosystem; Feldera is SQL with Rust and Python UDFs
- CPU time matters more than latency for simple filtering: on q0-q2, q14 and q22 Feldera used 20-60% more CPU-seconds than Flink

## How it is fast

Feldera is built on DBSP, an algebra for incremental view maintenance: every SQL program is compiled into a dataflow circuit of Rust operators that consume only the changes (weighted Z-set deltas) to their inputs and emit changes to their outputs, so work is proportional to what changed rather than to the size of the state. The operators run on a fixed pool of worker threads in one process, and state lives in Feldera's own in-memory traces or its LSM-style storage layer rather than in RocksDB, without the JVM's minimum heap; that is why stateless queries used 2 GiB against Flink's 16 GiB.

## What it costs

- SQL programs are compiled to Rust and then to native code, so deploying or changing a pipeline takes a compile step
- Enabling storage, needed when state outgrows RAM, cut throughput by about 4x on q13 and raised its CPU use to 7x Flink's
- A single-process engine at the time of this run; the scale-out mode is newer (announced October 2026)

## Problems with the evidence

- First-party, published September 2024; the Flink side is the 1.15 Docker image, from 2022, while Flink 1.20 and 2.x have since changed state handling
- The post states no Feldera version; Feldera has shipped hundreds of releases since, so its current numbers may differ in either direction
- Feldera ran Nexmark as SQL while Flink ran the upstream Nexmark implementation; both used built-in generators, so Kafka and network I/O are not measured
- Four Nexmark queries were dropped (q6 and q10 had no working Flink version, q11 and q21 used features Feldera lacked then)
- On q9, q13, q18 and q19 Feldera used more memory than Flink, up to 2.6x

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Feldera is up to 6.2× faster than Flink and, in most cases, uses less memory and CPU time.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> The speedup for in-memory Feldera versus Flink is up to 6.2×, with a geometric mean of 2.2×
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> For example, q7 is 6.2× faster in Feldera vs. Flink, and q16 and q20 are about 4.5× faster.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> q0 and other very simple queries perform about 1.5× faster with Feldera than Flink.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> q7, Feldera in-memory: 1,940,000 events/s q7, Feldera with storage: 2,020,000 events/s q7, Flink: 312,000 events/s
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> q16, Feldera in-memory: 1,040,000 events/s q16, Feldera with storage: 1,080,000 events/s q16, Flink: 220,000 events/s
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> q0, Feldera in-memory: 3,890,000 events/s q0, Feldera with storage: 4,030,000 events/s q0, Flink: 2,550,000 events/s
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> q13, Feldera in-memory: 0.80x Flink q13, Feldera with storage: 0.19x Flink
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> With q13 excluded, every remaining query runs at least 1.4× faster in Feldera (with or without storage).
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> Feldera uses between 0.03× and 2.6× as much memory of Flink, with a geometric mean of 0.24×
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> Feldera uses between 0.2× and 2.3× as much CPU time as Flink, with a geometric mean of 0.8×
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> We ran both the Flink and Feldera implementations on the same machine, which has a 64-core, 128-thread Threadripper 3990X CPU and 256 GB RAM, with Fedora Core 40 as the operating system.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> We ran Feldera as a single process configured with 16 worker threads and otherwise with default settings.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> running 8 Flink task manager containers, each allocated 2 cores, and one Flink job manager container.
>
> — [feldera.com/blog/nexmark-vs-flink](https://www.feldera.com/blog/nexmark-vs-flink)

> FROM flink:1.15
>
> — [github.com/feldera/feldera/blob/46e554b60bc012f4a96f3119d4df89d93b4…](https://github.com/feldera/feldera/blob/46e554b60bc012f4a96f3119d4df89d93b4bcbf8/benchmark/flink/Dockerfile)

> The `run-nexmark.sh` script in this directory supports running the [Nexmark](https://datalab.cs.pdx.edu/niagara/NEXMark/) benchmarks in comparable ways across a few different systems
>
> — [github.com/feldera/feldera/blob/46e554b60bc012f4a96f3119d4df89d93b4…](https://github.com/feldera/feldera/blob/46e554b60bc012f4a96f3119d4df89d93b4bcbf8/benchmark/README.md)

</details>
