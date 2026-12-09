# SparrowDB (embedded Cypher graph database in Rust, with Node.js, Python and Ruby bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> An embedded Cypher graph database whose 'faster than Neo4j' table counts a 1.9x-slower query as a win and is slower than Neo4j on five of eight queries.

| | |
|---|---|
| **Beats** | Neo4j 5.x server in Docker over Bolt TCP (JVM warmed), with Kùzu numbers copied from a 2023 paper |
| **Claimed result** | README (p50 µs, SparrowDB v0.1.15 vs Neo4j): Q1 point lookup 103 vs 321 ('3x faster'); Q2 range filter 3,600 vs 333 ('11x slower'); Q3 1-hop 55,500 vs 632; Q4 2-hop DISTINCT 613,000 vs 376; Q5 variable path 110,000 vs 501; Q6 COUNT(*) 2.2 vs 202 ('93x faster'); Q7 top-10 by degree 401 vs 17,588 ('44x faster'); Q8 mutual friends 670 vs 352, labelled '~2x faster' but about 1.9x slower (derived from page data). |
| **Workload** | Eight Cypher queries on the SNAP Facebook social graph (4,039 nodes, 88,234 edges), 50 warmup and 200 measured iterations. |
| **Metric** | p50 latency per query, µs |
| **OS** | macOS (cold-start figure) |
| **Last commit** | 2026-10-08 |
| **Platforms** | Rust crate, CLI and MCP server; npm prebuilt for macOS and Linux x64 glibc; Python bindings |
| **Install** | npm install sparrowdb (or build the Rust workspace) |
| **Links** | [repository](https://github.com/ryaker/sparrowdb) · [benchmark](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md) |

## Verdict

The headline 'Faster Than Neo4j' table mislabels its own data: Mutual Friends is 670 µs (0.72 ms in the summary) against Neo4j's 352 µs, which is about 1.9x slower, not '~2x faster' (derived from page data). Of eight queries, five are slower than Neo4j, by 11x for the range filter and roughly 88x, 1,630x and 220x for 1-hop, 2-hop and variable-length traversal (derived from page data). The three wins pit an in-process call against a Bolt round-trip to a server in Docker (point lookup, 3x) or read precomputed metadata (COUNT(*) from the catalog, 93x; top-10 by degree from a degree cache, 44x). The Kùzu column is copied from a paper rather than measured.

**Why tier C:** First-party README table; Neo4j version given only as 5.x, no hardware beyond 'macOS SSD' for cold start, and the comparison engine numbers come from a different setup (Kùzu from a paper).

## Use it when

- You want an embedded, serverless graph store for small graphs and mostly point lookups or counts

## Skip it when

- You expect faster traversal than Neo4j: multi-hop queries were 88-1,630x slower on a 4,039-node graph
- You need range filters or mutual-neighbour queries to beat a server database

## How it is fast

Where it wins it avoids work rather than doing it faster: no network hop or JVM for point lookups, COUNT(*) read from catalog metadata, and top-k by degree from a precomputed degree cache.

## What it costs

- Pre-1.0 (v0.1.x) with no parallel query execution

## Problems with the evidence

- The Q8 row and summary call a slower result '~2x faster'
- Neo4j measured through Docker and Bolt TCP, so the in-process engine skips a network round-trip
- Kùzu numbers come from a 2023 paper, not the same machine

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Q1 Point Lookup (indexed) | **103** | 321 | 280 | **3x faster** | | Q2 Range Filter | 3,600 | 333 | n/a | 11x slower | | Q3 1-Hop Traversal ² | 55,500 | 632 | 410 | slower | | Q4 2-Hop DISTINCT ² | 613,000 | 376 | 490 | slower | | Q5 Variable Path 1..3 ² | 110,000 | 501 | 620 | slower | | Q6 Global COUNT(*) | **2.2** | 202 | 150 | **93x faster** | | Q7 Top-10 by Degree | **401** | 17,588 | n/a |…
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

> | **Mutual Friends (Q8)** | **0.72ms** | 352µs | **2x faster** |
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

> Neo4j reference: measured locally, Neo4j Docker v5.x, Bolt TCP. Kùzu reference: Shi et al. VLDB 2023 Table 5, in-process.
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

> **Q6 (global COUNT):** 2.2µs — 93x faster. Catalog-level metadata, no scan.
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

> **Q7 (top-10 by degree):** 401µs — 44x faster. Pre-computed degree cache vs Neo4j's full adjacency scan.
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

> Dataset: SNAP Facebook social graph (4,039 nodes, 88,234 edges), 50 warmup + 200 iterations.
>
> — [github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce3413…](https://github.com/ryaker/sparrowdb/blob/479fb1847ec896d7271649524e14ce341331a835/README.md)

</details>
