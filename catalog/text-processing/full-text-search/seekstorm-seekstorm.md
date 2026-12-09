# SeekStorm (lexical search library and server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust lexical and vector search engine that shards each index per core; 7-9x lower latency than single-threaded Lucene and tantivy in its own benchmark, much less per core.

| | |
|---|---|
| **Beats** | Apache Lucene 10.3.0 (with bipartite-graph document reordering) and tantivy 0.25, each searching on a single thread in the search-benchmark-game |
| **Claimed result** | README: "**306 µs** average lexical latency: **8x lower** latency and **21x lower P99** than Lucene"; all queries, single field, top-k + count: average 2,656 µs (Lucene), 2,205 µs (tantivy), 306 µs (SeekStorm), 7.2x vs the better of the two and 8.7x vs Lucene; P99 34,920, 27,084 and 1,591 µs, 17.0x and 21.9x. Per query category "2.0x-9.5x" lower average latency and "3.1x-17.0x" lower P99 than the better of Lucene and tantivy. Sharding alone: "roughly 4-6x faster indexing and 3x lower query latency" than a non-sharded index, and 1.0.0's changelog: "4x shorter query latency with intra-query concurrency". From the benchmark's results file, mean of each query's best run over the 903 queries all three engines answer: top 10 + count 2,744 / 2,263 / 322 µs, top 10 only 626 / 1,169 / 338 µs (SeekStorm 1.85x faster than Lucene), count only 791 / 1,222 / 209 µs (derived from page data). |
| **Workload** | search-benchmark-game: 5 million English Wikipedia documents, stemming off, about 900 queries derived from the AOL query log, each run as union, intersection and phrase, plus a few single-term queries, collecting top 10 + count, top 10, or count; each engine reads queries on stdin and the best of 10 runs per query is kept. Single-field and multi-field variants. |
| **Metric** | query latency (average and P99) |
| **Hardware** | Lenovo ThinkPad P1 Gen 6, Intel Core i7-13700H, SK hynix 2 TB PCIe 4.0 NVMe SSD |
| **OS** | Ubuntu 24.04 LTS |
| **Toolchain** | Rust 1.90 (SeekStorm and tantivy adapters built with lto = true, opt-level 3, panic = abort); OpenJDK 21 for Lucene 10.3.0-bp; SeekStorm 1.0.0, tantivy 0.25 |
| **Measured** | 2025-10 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Windows, Linux and macOS; SIMD on x86-64 (AVX2) and AArch64 (NEON); library, REST server and Docker image |
| **Install** | cargo add seekstorm (5.3.0), or run the seekstorm_server binary or Docker image |
| **Links** | [repository](https://github.com/SeekStorm/SeekStorm) · [documentation](https://docs.rs/seekstorm) · [benchmark](https://github.com/SeekStorm/search-benchmark-game/tree/c9958358d63a7f8c8122105c156b0f51e03515e6) |

## Verdict

The README's 8.7x lower average latency than Lucene (7.2x against tantivy) and 21.9x lower P99 come from SeekStorm's fork of the search-benchmark-game, whose code and results are public. But the harness runs Lucene and tantivy single-threaded, while SeekStorm 1.0.0 splits the index into one shard per physical core and fans each query out across them, a change its changelog credits with 4x lower latency on its own. The comparison is therefore all cores against one, on the top-10-plus-count collector where Lucene and tantivy must visit every match. In the same results file, top 10 alone gives 338 µs against Lucene's 626 µs, a 1.85x gap.

**Why tier A:** The benchmark harness, engine adapters, Cargo profile and full per-query results are public, with the laptop, OS, Rust and JDK versions stated; it is run and published by SeekStorm's author, not independently.

## Use it when

- Single-query latency on a multi-core server matters more than throughput: a query uses all cores, which is where the 7-9x lower average and 17-22x lower P99 come from
- Phrase-heavy or union-heavy queries that need exact hit counts, where it was 6x to 13x lower average latency than Lucene in the benchmark

## Skip it when

- You run many concurrent queries: Lucene and tantivy already use one core per query, so the parallel speedup largely disappears under load
- You need only the top results without a total count: there Lucene was within 1.85x on the benchmark, despite running on one thread
- You need the Elasticsearch or OpenSearch ecosystem (distribution, aggregations, tooling); SeekStorm is a single-node library and server

## How it is fast

SeekStorm partitions documents into one shard per core and runs every query on all shards in parallel, re-scoring the merged top-k with global statistics so BM25 stays consistent. Within a shard it processes documents at a time with SIMD roaring-bitmap intersection and union, galloping intersection and its own early-termination top-k union, and it indexes bigrams and trigrams of frequent terms so phrase queries become lookups. The per-core sharding is the largest part of the README's margin: the harness keeps Lucene and tantivy on one thread per query.

## What it costs

- A query occupies every core, so per-query latency is bought with CPU that concurrent queries would otherwise use
- N-gram indexing of frequent terms makes the index larger and indexing slower in exchange for faster phrase search
- Young project with frequent breaking releases (1.0 in October 2025, 5.0 in November 2026) and index format changes

## Problems with the evidence

- The benchmark compares SeekStorm searching all shards in parallel (one per physical core, 14 on the i7-13700H) with Lucene and tantivy searching on a single thread, as the harness's README and Lucene's plain IndexSearcher show
- The headline uses top-10 plus count, which forces Lucene and tantivy to count every match and so defeats their block-max early termination
- First-party: run and published by SeekStorm's author on a laptop, with SeekStorm 1.0.0 from October 2025; the README now ships 5.3.0 with the same figures
- SeekStorm ranks with proximity scoring as well as BM25, so its top 10 may differ from Lucene's and tantivy's; hit counts agree on all 903 queries the three engines answered

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> **306 µs** average lexical latency: **8x lower** latency and **21x lower P99** than Lucene.
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> 5 million English Wikipedia documents, result type top-k + count, via the [search_benchmark_game](https://github.com/SeekStorm/search-benchmark-game/) (Lucene 10.3.0-bp, Tantivy 0.25, SeekStorm 1.0.0).
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> | **all queries**, average latency | 2,656 | 2,205 | **306** | **7.2x** | 8.7x | | **all queries**, tail latency (P99) | 34,920 | 27,084 | **1,591** | **17.0x** | 21.9x |
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> Across all eight query categories SeekStorm is **2.0x-9.5x** lower in average latency and **3.1x-17.0x** lower at P99 than the better of Lucene and Tantivy.
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> | union, single field | 5,894 | 4,150 | 439 | 9.5x | 13.4x |
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> Shards are lock-free, a query fans out to all shards in parallel, and the aggregated top-k is re-scored with global document frequencies and average document length, so BM25 ranking stays consistent across shards. Measured on 5 million Wikipedia documents: roughly **4-6x faster indexing and 3x lower query latency** than a non-sharded index.
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/README.md)

> - 4x shorter query latency with intra-query concurrency.
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/CHANGELOG.md)

> New create_index parameter `force_shard_number`: allows to set the number of shards. If None, then the number of physical processor cores is used.
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/CHANGELOG.md)

> ## [1.0.0] - 2025-10-22
>
> — [github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7…](https://github.com/SeekStorm/SeekStorm/blob/4bb74f4c0271b9c0152bd97635717b7d9e5d3121/CHANGELOG.md)

> Test are run in a single thread. Out of 10 runs, we only retain the best score, so Garbage Collection likely does not matter.
>
> — [github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c812…](https://github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c8122105c156b0f51e03515e6/README.md)

> - ThinkPad P1 Gen 6  - Processor Intel(R) Core(TM) i7-13700H  - SK hynix 2TB SSD PCIe 4.0 NVMe M.2  - Ubuntu 24.04 LTS  - Rust 1.90  - OpenJDK 21
>
> — [github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c812…](https://github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c8122105c156b0f51e03515e6/README.md)

> final IndexSearcher searcher = new IndexSearcher(reader);
>
> — [github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c812…](https://github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c8122105c156b0f51e03515e6/engines/lucene-10.3.0-bp/src/main/java/DoQuery.java)

> seekstorm = { version = "1.0.0", default-features = false }
>
> — [github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c812…](https://github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c8122105c156b0f51e03515e6/engines/seekstorm-1.0.0/Cargo.toml)

> lto = true opt-level = 3
>
> — [github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c812…](https://github.com/SeekStorm/search-benchmark-game/blob/c9958358d63a7f8c8122105c156b0f51e03515e6/engines/seekstorm-1.0.0/Cargo.toml)

</details>
