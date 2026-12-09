# clickhouse-arrow (native-protocol ClickHouse client with Arrow)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> ClickHouse client over the native protocol with Arrow RecordBatch I/O; 1.1x to 1.45x faster than the official HTTP client in its own benchmark.

| | |
|---|---|
| **Beats** | clickhouse 0.13, the official ClickHouse Rust client (ClickHouse/clickhouse-rs, HTTP with RowBinary), called clickhouse-rs in the README |
| **Claimed result** | Query of 500M rows from system.numbers_mt: 3.68s vs 4.56s for clickhouse-rs ('19% faster'). Inserts: 400k rows 188.21ms vs 255.80ms uncompressed (1.36x) and 223.60ms vs 303.35ms with LZ4 (1.36x); 10k rows 5.60ms vs 6.16ms (1.10x) and 5.20ms vs 7.53ms with LZ4 (1.45x). README summary: 'outperforms row binary format by 10-25%' (ratios derived from page data). |
| **Workload** | Criterion benchmarks against a ClickHouse server in a local container: a 500-million-row scalar SELECT from system.numbers_mt with LZ4 on both clients, and inserts of 10,000 to 400,000 rows of mixed integers, strings, timestamps and arrays, with and without LZ4. |
| **Metric** | time |
| **Hardware** | Apple M2 Pro (12-core), 16 GB RAM |
| **OS** | macOS, ClickHouse 25.5.2.47 in a container started by testcontainers |
| **Toolchain** | Rust 1.89.0, LTO |
| **Measured** | 2025-08-08 |
| **Last commit** | 2026-06-22 |
| **Platforms** | Tokio; ClickHouse native TCP protocol, TLS through rustls; MSRV 1.88 |
| **Install** | cargo add clickhouse-arrow |
| **Links** | [repository](https://github.com/georgeleepatterson/clickhouse-arrow) · [documentation](https://docs.rs/clickhouse-arrow) · [benchmark](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md) |

## Verdict

Its own benchmark shows modest wins over the official client: 19% faster reading 500 million UInt64 rows and 1.1x to 1.45x faster on inserts of 10,000 to 400,000 mixed-type rows. The query comparison collects every row into a Vec for the official client while clickhouse-arrow streams and drops batches, nobody else has repeated the numbers, and they predate clickhouse 0.14 and 0.15.

**Why tier A:** First-party, but the benchmark code is public and the README states the machine, the ClickHouse version and the rustc version with LTO.

## Use it when

- Your data is already in Arrow (DataFusion, Polars, arrow-rs) and you load or export it in bulk
- You want ClickHouse's native protocol from Rust

## Skip it when

- You map rows to plain structs: the official client is maintained by ClickHouse and the published gap is small
- You depend on HTTP-only features or proxies in front of ClickHouse

## How it is fast

It talks ClickHouse's native TCP protocol, which sends data as column blocks, and reads and writes those blocks directly as Arrow arrays, so a column is copied as one buffer instead of being encoded and decoded row by row. The official crate uses HTTP with the row-oriented RowBinary format and serde for each row.

## What it costs

- Pulls in arrow-rs, a large dependency
- Single maintainer and 0.x releases; the official crate is maintained by ClickHouse

## Problems with the evidence

- First-party benchmark, one laptop, ClickHouse in a local container; no independent repeat
- In the query benchmark the official client calls fetch_all, collecting all 500 million rows into a Vec, while clickhouse-arrow streams and drops each batch
- The README numbers were added in August 2025 against clickhouse 0.13. The official crate is now at 0.15; its 0.14 release switched fetches to RowBinaryWithNamesAndTypes with schema validation and warns this may slow fetches unless validation is disabled, so the gap may have changed in either direction, and no rerun was published
- Insert inputs are prepared outside the timed loop, as an Arrow RecordBatch for clickhouse-arrow and as Rust structs for the official client, so converting application data to Arrow is not counted
- An older independent benchmark (go-faster/ch-bench, 2022) put the official crate's HTTP path (clickhouse 0.9) at 10s against 614ms for a native-protocol Rust driver on a 500-million-row read. It predates the official crate's 0.11 query speedups ('up to 40%'), but suggests the protocol, not this crate alone, drives much of the difference

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks run on Apple M2 Pro (12-core) with 16GB RAM using `ClickHouse` 25.5.2.47 and Rust 1.89.0 with LTO optimizations.
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> #### Query Performance (500M rows) - **clickhouse-arrow**: 3.68s (19% faster than clickhouse-rs) - **clickhouse-rs**: 4.56s
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> | Rows | clickhouse-arrow (none) | clickhouse-arrow (LZ4) | clickhouse-rs (none) | clickhouse-rs (LZ4) |
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> | 10k  | 5.60ms                 | 5.20ms                 | 6.16ms              | 7.53ms            |
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> | 400k | 188.21ms               | 223.60ms               | 255.80ms            | 303.35ms          |
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> **Arrow format** consistently outperforms row binary format by 10-25%
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> *Benchmarks use realistic workloads with mixed data types (integers, strings, timestamps, arrays) representative of typical `ClickHouse` usage patterns.
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/README.md)

> clickhouse = { version = "0.13" }
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab38f4ec70731254ba403677871/clickhouse-arrow/Cargo.toml)

> let result = client.query(query).fetch_all::<ChTestRow>().await.unwrap();
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab38f4ec70731254ba403677871/clickhouse-arrow/benches/scalar.rs)

> let query = format!("SELECT number FROM system.numbers_mt LIMIT {rows}");
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab38f4ec70731254ba403677871/clickhouse-arrow/benches/scalar.rs)

> while let Some(result) = stream.next().await {                     drop(result.unwrap());
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab38f4ec70731254ba403677871/clickhouse-arrow/benches/scalar.rs)

> .with_url(ch.get_http_url())
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/c7ba6de060e0eab38f4ec70731254ba403677871/clickhouse-arrow/benches/common/mod.rs)

> clickhouse = { version = "0.14" }
>
> — [github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900e…](https://github.com/georgeleepatterson/clickhouse-arrow/blob/1c2c2ed2079900ebdd39a32842d4f371842cac16/clickhouse-arrow/Cargo.toml)

> - query: due to `RowBinaryWithNamesAndTypes` format usage, there might be an impact on fetch performance, which largely   depends on how the dataset is defined. If you notice decreased performance, consider disabling validation by using   `Client::with_validation(false)`.
>
> — [github.com/ClickHouse/clickhouse-rs/blob/8f971275bdd453960a365c5715…](https://github.com/ClickHouse/clickhouse-rs/blob/8f971275bdd453960a365c57152291e4e299124a/CHANGELOG.md)

> - query: increase performance up to 40%.
>
> — [github.com/ClickHouse/clickhouse-rs/blob/8f971275bdd453960a365c5715…](https://github.com/ClickHouse/clickhouse-rs/blob/8f971275bdd453960a365c57152291e4e299124a/CHANGELOG.md)

> | [clickhouse_driver][rs] (Rust)                | 614ms | 9M   | 1.72x |
>
> — [github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d…](https://github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d2662511f/README.md)

> | [loyd/clickhouse.rs][rs-http] (Rust, HTTP)    | 10s   | 7.2M | 28x   |
>
> — [github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d…](https://github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d2662511f/README.md)

> clickhouse = "0.9"
>
> — [github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d…](https://github.com/go-faster/ch-bench/blob/1c9e8e92fb9684a40a5ff4ac36acce0d2662511f/ch-bench-rust-http/Cargo.toml)

</details>
