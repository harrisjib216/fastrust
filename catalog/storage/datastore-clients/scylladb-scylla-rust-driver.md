# scylla (ScyllaDB Rust Driver, async CQL driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust shard-aware CQL driver for ScyllaDB and Cassandra; about 3x faster than gocql in a 2021 run, level with the DataStax C++ driver in charts.

| | |
|---|---|
| **Beats** | cassandra-cpp, the Rust bindings to the DataStax C++ driver (cpp-driver), and the DataStax C++ driver itself; gocql with ScyllaDB's shard-awareness patch and the original cdrs in the one text-number run |
| **Claimed result** | Hackathon run, 10 million prepared statements at a fixed concurrency of 1,024 on a 3-node cluster with 2 shards per node, wall time from time: writes real 0m18.310s vs 0m59.658s for gocql and 12m34.761s for cdrs; reads 0m23.928s vs 1m6.276s and 12m50.929s; mixed 0m19.715s vs 1m3.409s and 13m28.133s. That is 3.3x, 2.8x and 3.2x faster than gocql and 41x faster than cdrs on writes (ratios derived from page data). Against the multithreaded C++ driver, charts only: 'generally either just as fast or even slightly faster'. ScyllaDB's later Go driver was '2X faster than its Rust counterpart' inserting 100 million rows. |
| **Workload** | Inserting, selecting and mixing 10 million prepared statements with at most 1,024 requests in flight against a 3-node ScyllaDB cluster (hackathon); ScyllaDB's mid-2021 charts cover read-only, write-only and 50/50 workloads on 1M to 100M rows at concurrency 512 to 8,192; cdrs-tokio's charts time 1 million inserts, selects and mixed operations at concurrency 512 to 8,192. |
| **Metric** | time |
| **Hardware** | Hackathon: 3-node ScyllaDB cluster with 2 shards per node, loader not stated. Mid-2021 charts: three i3.4xlarge ScyllaDB 4.4 nodes and a c5.9xlarge (36 vCPU) loader on AWS |
| **OS** | Linux (output of the time command); distribution not stated |
| **Measured** | 2021-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Tokio; ScyllaDB and Apache Cassandra; TLS through OpenSSL or rustls; MSRV 1.96 |
| **Install** | cargo add scylla |
| **Links** | [repository](https://github.com/scylladb/scylla-rust-driver) · [documentation](https://docs.rs/scylla) · [benchmark](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/) |

## Verdict

The text numbers come from a hackathon prototype in early 2021: 2.8x to 3.3x faster than gocql and about 40x faster than the original cdrs on 10 million prepared statements. Against the C++ driver, the Rust default it replaces, the published results are charts only: ScyllaDB's own mid-2021 runs found it 'just as fast or even slightly faster', and cdrs-tokio's late-2021 charts show it level with cassandra-cpp. A 2022 post by ScyllaDB says its new Go driver was 2x faster than the Rust driver, and nothing has been published since.

**Why tier C:** First-party numbers with public benchmark code, but the run with text numbers names no loader machine or toolchain, and the comparisons with the C++ driver exist only as chart images (ScyllaDB's and cdrs-tokio's).

## Use it when

- You talk to ScyllaDB or Cassandra from async Rust; it is the maintained default, and ScyllaDB builds its C++, Node.js, Python and C# drivers on it
- You want shard-aware and tablet-aware routing, which the DataStax drivers do not do

## Skip it when

- You are replacing cassandra-cpp only for speed: the published comparisons have them level
- Your application issues requests at a low rate on a busy executor: the default write-coalescing delay can add latency there, and its docs say to measure before relying on it

## How it is fast

The driver is fully async on Tokio and shard-aware: it computes each partition key's token, opens a connection per ScyllaDB shard and sends each request straight to the replica shard that owns it, saving a hop inside the server. Requests on a connection are multiplexed by stream id, writes are buffered and by default coalesced into fewer syscalls, and since 0.15 rows are deserialized lazily into the caller's types instead of through an intermediate CqlValue.

## What it costs

- Tokio only
- High MSRV (1.96 at 1.10.0)
- Write coalescing trades a small delay for fewer syscalls, which can raise latency at low request rates

## Problems with the evidence

- The only text numbers come from the hackathon prototype in early 2021, against a gocql patched by ScyllaDB and the original cdrs, not the cdrs-tokio fork or the C++ driver
- The mid-2021 results against the C++ driver are matplotlib charts with no figures in text; the benchmark repository itself says the chart is pretty old and its driver names have changed
- cdrs-tokio's December 2021 charts, run by a competitor, show scylla, cassandra-cpp 2.16.0 and cdrs-tokio within about 20% of each other on inserts; on selects cassandra-cpp was well ahead of scylla with one connection per node and level with scylla's larger pool
- In late 2021 latte's author found scylla slower than cassandra-cpp and using twice the CPU, from at least one syscall per query; ScyllaDB fixed it with write buffering, but no new comparison was published
- ScyllaDB's 2022 Go driver post measured its new Go driver 2x faster than the Rust driver on 100 million inserts, crediting request coalescing, which the Rust driver has since adopted; no rerun was published
- All numbers are from 2021 and 2022 (driver 0.x); none cover the 1.x releases

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> The benchmark's goal was to send 10 million prepared statements as fast as possible, given a fixed concurrency of 1,024.
>
> — [scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/)

> All drivers were compared against the same 3-node ScyllaDB cluster, each node having 2 shards. We compared against GoCQL (enhanced by us with shard awareness) and cdrs.
>
> — [scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/)

> gocql scylla-rust-driver cdrs Writes real 0m59.658s user 15m21.846s sys 2m32.438s real 0m18.310s user 1m44.170s sys 0m36.318s real 12m34.761s
>
> — [scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/)

> Reads real 1m6.276s user 17m35.803s sys 2m46.497s real 0m23.928s user 1m52.654s sys 0m41.791s real 12m50.929s
>
> — [scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/)

> real 1m3.409s user 17m23.127s sys 2m29.905s real 0m19.715s user 1m51.372s sys 0m35.209s real 13m28.133s
>
> — [scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/](https://www.scylladb.com/2021/02/17/scylla-developer-hackathon-rust-driver/)

> All tests were performed on a 3-node cluster of ScyllaDB 4.4 running on i3.4xlarge AWS instances and a powerful c5.9xlarge loader instance on which the drivers were used.
>
> — [scylladb.com/2021/07/13/scylla-rust-driver-update-and-benchmarks/](https://www.scylladb.com/2021/07/13/scylla-rust-driver-update-and-benchmarks/)

> it was generally either just as fast or even slightly faster than the multithreaded C++ driver (cpp-multi) and left other tested drivers far behind.
>
> — [scylladb.com/2021/07/13/scylla-rust-driver-update-and-benchmarks/](https://www.scylladb.com/2021/07/13/scylla-rust-driver-update-and-benchmarks/)

> This chart is pretty old. A lot has changed since it was created, including driver names used here.
>
> — [github.com/cvybhu/rust-driver-benchmarks/blob/c5e6c6658ec0a348d6f63…](https://github.com/cvybhu/rust-driver-benchmarks/blob/c5e6c6658ec0a348d6f6368f48802946ee2166b4/README.md)

> * `cpp-multi` - [Datastax Cassandra C++ Driver](https://github.com/datastax/cpp-driver)
>
> — [github.com/cvybhu/rust-driver-benchmarks/blob/c5e6c6658ec0a348d6f63…](https://github.com/cvybhu/rust-driver-benchmarks/blob/c5e6c6658ec0a348d6f6368f48802946ee2166b4/README.md)

> have been made against the latest (master as of 03-12-2021) versions of respective libraries (except cassandra-cpp: 2.16.0) and protocol version 4.
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> - `cassandra-cpp` - Rust bindings for Datastax C++ Driver, running on multiple   threads using Tokio
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> it proved to be unpleasantly slower than one of the competing drivers, cassandra-cpp, which is a Rust wrapper of a C++ CQL driver.
>
> — [scylladb.com/2022/01/12/async-rust-in-practice-performance-pitfalls…](https://www.scylladb.com/2022/01/12/async-rust-in-practice-performance-pitfalls-profiling/)

> The scylla-rust-driver tended to cause twice as much CPU usage than the original back-end based on cassandra-cpp.
>
> — [scylladb.com/2022/01/12/async-rust-in-practice-performance-pitfalls…](https://www.scylladb.com/2022/01/12/async-rust-in-practice-performance-pitfalls-profiling/)

> Benchmark: Insert 100 million rows concurrently, evenly distributed across workers.
>
> — [scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-…](https://www.scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-and-its-rust-counterpart/)

> It turns out that the new Go driver is almost 4x faster than its predecessor and 2X faster than its Rust counterpart
>
> — [scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-…](https://www.scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-and-its-rust-counterpart/)

> The big difference between our Rust and Go drivers comes from coalescing; however, even with this optimization disabled in the Go driver, it's still a bit faster.
>
> — [scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-…](https://www.scylladb.com/2022/10/12/a-new-scylladb-go-driver-faster-than-gocql-and-its-rust-counterpart/)

> /// This gives the driver an opportunity to collect more write requests     /// and write them in a single syscall, increasing the efficiency.
>
> — [github.com/scylladb/scylla-rust-driver/blob/090fc4c544fedad49cf7d60…](https://github.com/scylladb/scylla-rust-driver/blob/090fc4c544fedad49cf7d607df48f85b452b9fde/scylla/src/client/session_builder.rs)

> /// However, this optimization may worsen latency if the rate of requests     /// issued by the application is low, but otherwise the application is     /// heavily loaded with other tasks on the same tokio executor.
>
> — [github.com/scylladb/scylla-rust-driver/blob/090fc4c544fedad49cf7d60…](https://github.com/scylladb/scylla-rust-driver/blob/090fc4c544fedad49cf7d607df48f85b452b9fde/scylla/src/client/session_builder.rs)

> deserialized lazily, directly into user-defined types
>
> — [scylladb.com/2025/03/31/inside-scylladb-rust-driver-1-0/](https://www.scylladb.com/2025/03/31/inside-scylladb-rust-driver-1-0/)

</details>
