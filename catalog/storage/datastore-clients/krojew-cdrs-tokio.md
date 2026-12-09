# cdrs-tokio (pure-Rust Cassandra/ScyllaDB driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> A configurable pure-Rust Cassandra driver whose only published benchmark, chart-only from 2021, shows it level with or behind cassandra-cpp rather than faster.

| | |
|---|---|
| **Beats** | cassandra-cpp (Rust bindings to the DataStax C++ driver 2.16.0); the scylla crate and gocql also in the charts |
| **Claimed result** | No numbers in text. Bar charts of total time for a million inserts, selects and mixed operations at five concurrency levels put cdrs-tokio roughly level with cassandra-cpp on inserts and behind it on most select and mixed runs; no speedup is claimed. |
| **Workload** | 1M inserts, 1M selects and 1M mixed operations at concurrency 512, 1024, 2048, 4096 and 8192, with cdrs-tokio and the scylla crate each in a small pool (one connection per node) and a large pool (twice the physical cores), cassandra-cpp driven from Tokio, and gocql; protocol version 4. |
| **Metric** | time |
| **Toolchain** | Library versions from master as of 03-12-2021, cassandra-cpp 2.16.0; rustc not stated |
| **Last commit** | 2026-11-04 |
| **Platforms** | portable; Tokio runtime, rustls for TLS |
| **Install** | cargo add cdrs-tokio |
| **Links** | [repository](https://github.com/krojew/cdrs-tokio) · [documentation](https://docs.rs/cdrs-tokio) · [benchmark](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md) |

## Verdict

The README's only performance evidence is three bar charts (1M inserts, selects and mixed operations at five concurrency levels) from late 2021 with protocol v4. Read off the charts, cdrs-tokio is roughly level with cassandra-cpp on inserts but slower on selects and mixed operations at most concurrency levels, especially with a single connection per node, and the scylla crate with a large pool is as fast or faster throughout; the README itself only says performance 'will vary depending on use case'. It is not shown to be faster than the default.

**Why tier D:** First-party, numbers only in images, no hardware, cluster setup or benchmark code described, and the run dates from 2021.

## Use it when

- You want a pure-Rust Cassandra driver with no C++ dependency and fine-grained control over pools, load balancing and retries
- You need CQL protocol v5 or Yugabyte YCQL JSONB support

## Skip it when

- Throughput is the goal: the scylla crate with a large pool was as fast or faster in the same charts
- You expect it to beat the DataStax C++ driver: the charts don't show that

## How it is fast

Async I/O on Tokio with configurable connection pools, topology-aware load balancing and speculative execution; the README presents configurability rather than raw speed as the way to tune it.

## What it costs

- More knobs to tune than the scylla crate; the README says peak performance depends on configuring it for the use case

## Problems with the evidence

- Chart-only evidence; values can only be read approximately from the images
- Measured against library versions from 2021 with protocol v4; both drivers have changed a great deal since
- No hardware, cluster topology or benchmark code is given

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Due to high configurability of **CDRS**, the performance will vary depending on use case.
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> have been made against the latest (master as of 03-12-2021) versions of respective libraries (except cassandra-cpp: 2.16.0) and protocol version 4.
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> `cdrs-tokio-small-pool` - **CDRS** with a single connection per node
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> `cassandra-cpp` - Rust bindings for Datastax C++ Driver, running on multiple   threads using Tokio
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> <img src="./perf-inserts.png" alt="insert benchmark"> <img src="./perf-selects.png" alt="select benchmark"> <img src="./perf-mixed.png" alt="mixed benchmark">
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> Knowing given use case, CDRS can be optimized for peak performance.
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/README.md)

> license = "MIT/Apache-2.0"
>
> — [github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f…](https://github.com/krojew/cdrs-tokio/blob/165fe163c5fc7648d37a82398c18d967f3c5ffa5/cdrs-tokio/Cargo.toml)

</details>
