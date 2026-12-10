# Arroyo (streaming SQL engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust streaming SQL engine on Arrow and DataFusion; its '10x faster sliding windows than Flink' rests on two 2023 charts with no Flink version or setup.

| | |
|---|---|
| **Beats** | Apache Flink sliding (hop) windows, version not stated (Flink 1.16 was the current release in March 2023) |
| **Claimed result** | Blog post title: "10x faster sliding windows: how our Rust streaming engine beats Flink". The text gives no figures beyond the chart captions, "2 second slide at 500k events per second, varied width" and "60 second width for 3 minutes over 200K EPS, varied slide", and says Flink's throughput "shows a drastic drop-off as you decrease the slide" while Arroyo's stays nearly constant. Its explanation: Flink updates width/slide windows per event, "For a 1 hour / 5 second window that's 720 updates!" |
| **Workload** | A count of bids per auction over a hop window, SELECT auction_id, hop(interval '2 seconds', interval '2 minutes'), count(*) ... GROUP BY 1,2, in a Nexmark-style bid stream; one chart varies the window width at a 2-second slide and 500k events/s, the other varies the slide at a 60-second width and 200k events/s. |
| **Metric** | throughput (events/s) |
| **Measured** | 2023-03-18 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS; single binary, Docker image and Kubernetes (Helm); also run by Cloudflare as Cloudflare Pipelines |
| **Install** | brew install arroyosystems/tap/arroyo, or docker run ghcr.io/arroyosystems/arroyo:latest |
| **Links** | [repository](https://github.com/ArroyoSystems/arroyo) · [documentation](https://doc.arroyo.dev/) · [benchmark](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows) |

## Verdict

The "10x faster sliding windows" claim rests on two unlabelled charts from March 2023 with no Flink version, configuration, hardware or code. The mechanism is real for Flink's DataStream and legacy GROUP BY HOP windows, which update width/slide windows per event, but Flink SQL has had a Window TVF hop aggregation since 1.13 that shares slices between windows, and the post doesn't say which one it measured. It is one narrow operator, not a general speed claim, and nothing newer compares the engines.

**Why tier D:** First-party blog post; the only numbers are the 10x in its title and the input rates on two charts, with no Flink version, settings, hardware or benchmark code.

## Use it when

- You need many overlapping sliding windows with a short slide over a long width, the case the post measured
- You want streaming SQL as one binary without running a JVM cluster

## Skip it when

- You are choosing it over Flink for speed in general: the only published comparison is this one operator in 2023
- You already use Flink SQL's Window TVF HOP aggregation, which splits hop windows into shared slices and may not show the cliff the post describes
- You need Flink's breadth: its connector ecosystem, DataStream API, CEP and years of production use

## How it is fast

For a sliding window Arroyo keeps one counter per slide-sized bin for each key and, when a window closes, adds the newest bin and subtracts the one leaving, so per-event work doesn't grow with width/slide. Flink's DataStream sliding windows assign each event to every overlapping window (720 window updates per event for a 1-hour window sliding every 5 seconds). Since version 0.10 (2024) Arroyo's SQL operators run on Arrow record batches through DataFusion.

## What it costs

- Far smaller ecosystem than Flink: fewer connectors, no general-purpose Java/Scala API, and less production history
- Pre-1.0 (0.16): APIs and state formats can change between releases
- Development is led by Cloudflare since its 2025 acquisition, which also runs it as a managed service

## Problems with the evidence

- The 10x appears only in the title; the charts have no labelled values in the page text and there is no benchmark repository
- No Flink version, state backend, parallelism or hardware is given, and the post doesn't say whether Flink ran the DataStream API, the legacy GROUP BY HOP syntax or the Window TVF HOP aggregation
- Flink's Window TVF aggregation (since 1.13) assigns hop windows to slices that are shared and merged when a window is emitted; Flink's docs now deprecate the legacy group window syntax in its favour
- Benchmarked on Arroyo's pre-2024 engine, before it was rebuilt on Arrow and DataFusion in 0.10
- The only outside run found is by mq-bridge, a competing Rust data-movement tool, in its October 2026 ETL benchmark README (Apple M1, both tools in Docker): a stateless Kafka-to-JSONL projection of 1M rows ran at 566,991 rows/s on Arroyo 0.15.0 vs 599,031 for mq-bridge-app 0.4.19 with about twice the peak memory (362 vs 186 MiB); it uses no windows and no Flink, so it does not test the sliding-window claim

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> 10x faster sliding windows: how our Rust streaming engine beats Flink
>
> — [arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows)

> In Flink, throughput shows a drastic drop-off as you decrease the slide, while Arroyo is able to keep nearly constant throughput across smaller slides, and at constant slides across larger windows.
>
> — [arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows)

> 2 second slide at 500k events per second, varied width
>
> — [arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows)

> 60 second width for 3 minutes over 200K EPS, varied slide
>
> — [arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows)

> For each event, width / slide windows need to be updated. For a 1 hour / 5 second window that's 720 updates!
>
> — [arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows](https://www.arroyo.dev/blog/how-arroyo-beats-flink-at-sliding-windows)

> * _High performance SQL_: SQL is a first-class concern, with consistently excellent performance
>
> — [github.com/ArroyoSystems/arroyo/blob/aa8ed73564c7944ce6c6c99c87178c…](https://github.com/ArroyoSystems/arroyo/blob/aa8ed73564c7944ce6c6c99c87178c698ef629ed/README.md)

> Flink supports TUMBLE, HOP and CUMULATE types of window aggregations, which can be defined on either event or processing time attributes.
>
> — [nightlies.apache.org/flink/flink-docs-release-1.13/docs/dev/table/s…](https://nightlies.apache.org/flink/flink-docs-release-1.13/docs/dev/table/sql/queries/window-agg/)

> A {@link SliceAssigner} which shares slices for windows, which means a window is divided into
>
> — [github.com/apache/flink/blob/122d507da31640b502b4dc021eb1545c0d6202…](https://github.com/apache/flink/blob/122d507da31640b502b4dc021eb1545c0d620241/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/slicing/SliceSharedAssigner.java)

> <p>Classical window of {@link SliceSharedAssigner} is hopping window.
>
> — [github.com/apache/flink/blob/122d507da31640b502b4dc021eb1545c0d6202…](https://github.com/apache/flink/blob/122d507da31640b502b4dc021eb1545c0d620241/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/slicing/SliceSharedAssigner.java)

> Warning: Group Window Aggregation is deprecated.
>
> — [nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/s…](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/window-agg/)

> encouraged to use Window TVF Aggregation which is more powerful and effective.
>
> — [nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/s…](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/window-agg/)

> | Machine | Apple M1, 8 cores, 8 GB RAM, in ordinary desktop use |
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> | mq-bridge-app projection (+ `transform`) | 1.669 s | 599,031 rows/s | 0.123 s | 186 MiB |
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> | Arroyo projection | 1.764 s | 566,991 rows/s | 0.548 s | 362 MiB |
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> Arroyo's stateful features are intentionally not exercised.
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

</details>
