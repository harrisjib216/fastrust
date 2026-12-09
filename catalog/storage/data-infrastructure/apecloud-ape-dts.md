# ape-dts (MySQL/Postgres/Mongo/Redis data migration and CDC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> Rust data-migration and CDC tool; its 2024 benchmark had it 6-31x Debezium's rows/s for MySQL to MySQL, a comparison the current docs no longer carry.

| | |
|---|---|
| **Beats** | Debezium (debezium/connect 2.7, MySQL source to a JDBC sink through Kafka Connect) on a 4c8g node |
| **Claimed result** | MySQL to MySQL snapshot on 4c8g: 126582 rows/s vs 4051 for Debezium; CDC, updates on 10 tables: 19450 vs 3175 rows/s; updates on 1 table: 26287 vs 2951 rows/s. Ratios about 31x, 6.1x and 8.9x (derived from page data) |
| **Workload** | MySQL to MySQL migration of sysbench data: a snapshot of 10 tables x 5,000,000 rows, and CDC replay of about 3,200,000 oltp_update_index binlog changes spread over 10 tables or concentrated on 1. |
| **Metric** | throughput (rows per second) |
| **Hardware** | Three Baidu BCC 8c16g machines (source MySQL, target MySQL, migration task); ape-dts limited to 1c2g/2c4g/4c8g, Debezium 4c8g |
| **Toolchain** | ape-dts 2.0.x vs debezium/connect:2.7; MySQL 8.2.0 |
| **Measured** | 2024-10 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux (Docker image apecloud/ape-dts, or build with cargo) |
| **Install** | docker pull apecloud/ape-dts (or cargo build --release from the repository) |
| **Links** | [repository](https://github.com/apecloud/ape-dts) · [documentation](https://github.com/apecloud/ape-dts/tree/main/docs/en) · [benchmark](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md) |

## Verdict

The October 2024 benchmark, run by the authors with sysbench between two 8c16g MySQL 8.2.0 hosts, has ape-dts at 126582 rows/s against Debezium's 4051 for a snapshot copy (31x) and 19450 vs 3175 (10 tables) and 26287 vs 2951 (1 table) rows/s for CDC, 6x to 9x (derived from page data). The Debezium setup and connector configuration are not given beyond a pointer to Debezium's own 2000-6000 rows/s JDBC sink figure, and Debezium's pipeline also goes through Kafka. The current docs drop Debezium entirely and compare only ape-dts releases, so the head-to-head is a single, unrevisited first-party run.

**Why tier C:** First-party; the sysbench commands and machine sizes are published, but not the Debezium configuration, and the comparison has not been repeated since 2024.

## Use it when

- Point-to-point MySQL/Postgres/Mongo/Redis migration or CDC where you don't need Kafka in the middle
- Small machines: the 1c2g ape-dts run already beat the 4c8g Debezium figure

## Skip it when

- You already run Kafka Connect and need Debezium's connector ecosystem and event stream
- AGPL-3.0 is a problem for how you would ship or host it

## How it is fast

Reads the binlog or table snapshot and writes straight to the target with batched, multi-row statements and a parallelizer that splits work by table and key, in one process with no Kafka hop or JVM.

## What it costs

- No Kafka topic in between: other consumers can't replay the change stream

## Problems with the evidence

- Debezium's configuration (batch size, sink mode) is not published; the docs cite Debezium's own 2000-6000 rows/s range for its JDBC sink
- The Debezium comparison was dropped in later docs, which compare ape-dts versions only
- Target MySQL ran at 552% CPU under ape-dts vs 51.2% under Debezium, so the target was also doing far more work

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Run tests with ape_dts and [debezium](https://github.com/debezium/debezium).
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> The source database, target database, and data migration task are located on 3 Baidu BCC machines within the same network, each with a specification of 8c16g.
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> Generate 10 tables through sysbench oltp_read_write, each with 5,000,000 records.
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> | ape_dts | 4c8g | 126582 | 13.8% / 5.2% | 552% / 5.1% | | debezium | 4c8g |	4051 | 21.5% / 5.2% | 51.2% / 5.1% |
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> According to [debezium official](https://debezium.io/blog/2023/12/20/JDBC-sink-connector-batch-support/): RPS varies between 2000 and 6000 depending on batch.size and the storage format of data in Kafka.
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> Generate binlogs on 10 tables through sysbench oltp_update_index, about 3,200,000 records.
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> | ape_dts | 4c8g | 19450 | 19.2% / 5.2% | 689% / 5.1% | | debezium | 4c8g | 3175 | 17.9% / 5.2% | 118% / 5.1% |
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> | ape_dts | 4c8g | 26287 | 18.2% / 5.2% | 685% / 6.5% | | debezium | 4c8g | 2951 | 20.4% / 5.2% | 98% / 6.5% |
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> | Version | mysql:8.2.0| mysql:8.2.0 |
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/docs/en/benchmark.md)

> | ape_dts:2.0.1	| debezium/connect:2.7 |
>
> — [github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e0…](https://github.com/apecloud/ape-dts/blob/b6748038c8a2471fb48a114be856a146e08acfef/README.md)

> | Node Specs | ape-dts 2.0.26.1 (Rows/s) | ape-dts 2.0.25 (Rows/s) | ape-dts 2.0.23 (Rows/s) |
>
> — [github.com/apecloud/ape-dts/blob/56678c023cc7bbc411ae921bce702039d8…](https://github.com/apecloud/ape-dts/blob/56678c023cc7bbc411ae921bce702039d86ed2b6/docs/en/benchmark.md)

</details>
