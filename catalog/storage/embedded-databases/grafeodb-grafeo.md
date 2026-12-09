# Grafeo (embeddable graph database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Embeddable Rust graph database with GQL, Cypher, SPARQL and SQL/PGQ; in its own benchmark suite it leads on many pattern-matching and traversal queries but trails NeuG or LadybugDB on others.

| | |
|---|---|
| **Beats** | Other in-process graph databases run single-threaded on the same CI machine, chiefly LadybugDB 0.22.3 (the community fork of Kùzu) and NeuG 0.3.1; Oxigraph 0.5.13 for SPARQL |
| **Claimed result** | Single-threaded, medium scale, ms, Grafeo vs LadybugDB vs NeuG: triangles through a person 9.34 vs 38.4 vs 10.9; common friends 6.18 vs 21.9 vs 64.9; BFS 29.0 vs 160 vs 52.8; IS2 recent messages 5.16 vs 512 vs 4.52; IS4 message content 2.21 vs 67.9 vs 1.64; 2-hop 259 vs 189 vs 132; aggregation 14.0 vs 4.94 vs 11.7; property filter with average 82.6 vs 7.99 vs 11.6; WCC 92.3 vs failing vs 27.4. LDBC SNB load 2.10 s vs 2.03 s vs 5.52 s (DuckDB + DuckPGQ 1.25 s). SPARQL, Grafeo vs Oxigraph: label scan 193 vs 399; 2-hop 1464 vs 3313; triangles through a person 12319 vs 2280. |
| **Workload** | graph-bench: loading an LDBC SNB-like social network and Graphalytics graph at medium scale into each in-memory engine, then timing scans, 1- and 2-hop traversals, pattern matching, LDBC interactive short reads, BFS/WCC/PageRank and the same queries in SPARQL and SQL/PGQ, each through the engine's Python binding |
| **Metric** | query time (ms) and load time (s) |
| **Hardware** | AWS aarch64 instance, 16 cores |
| **OS** | Linux 6.5.0-1024-aws, glibc 2.35 |
| **Toolchain** | Grafeo 0.6.3 from PyPI; each engine's PyPI build, configured single-threaded where it allows |
| **Measured** | 2026-11-16 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Linux, macOS, Windows; bindings for Python, JavaScript/WASM, Go, C#, Dart; MSRV 1.100 |
| **Install** | cargo add grafeo (or pip install grafeo) |
| **Links** | [repository](https://github.com/GrafeoDB/grafeo) · [documentation](https://docs.grafeo.dev/) · [benchmark](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md) |

## Verdict

The README says Grafeo 'is among the fastest embedded graph databases', and in its own graph-bench run it often is: 9.34 ms vs LadybugDB's 38.4 ms for triangles through a person, 29.0 ms vs 160 ms for BFS, 5.16 ms vs 512 ms for IS2. But NeuG beat it on most LDBC short reads and on WCC, LadybugDB was 10x faster on property filter with average and faster on 2-hop, and Oxigraph was 5.4x faster on SPARQL triangles, so it is one of several leaders, not a consistent winner. The Neo4j, FalkorDB and ArcadeDB columns come from a different machine and cannot be compared with Grafeo's.

**Why tier A:** Runnable public suite (graph-bench, commit dc7c477) with every engine's version, thread settings, machine and run date stated; it is written and run by the Grafeo project, with only some of the benchmarks taken from LDBC.

## Use it when

- You want an embedded graph database in a Rust or Python process with several query languages over one store
- Your workload is pattern matching (triangles, common neighbours) or BFS, where Grafeo led in graph-bench

## Skip it when

- Your queries are mostly filtered scans and aggregations, where LadybugDB and NeuG were several times faster
- You run SPARQL with cyclic joins, where Oxigraph was 5.4x faster on triangles

## How it is fast

Columnar storage with dictionary, delta and RLE compression and zone maps, CSR-style adjacency, and a push-based vectorized executor (one thread per query) with a cost-based join optimizer; traversal- and join-heavy patterns gain most, while plain filtered scans and aggregations were where other engines led.

## What it costs

- Memory use above NeuG and DuckDB for the same loaded graph (93.8 MiB vs 28.8 MiB and 63.7 MiB for LDBC SNB)
- A young project (0.6) with a fast-moving API

## Problems with the evidence

- First-party suite: Grafeo's authors chose the benchmarks and run them in Grafeo's CI
- Neo4j, ArcadeDB, FalkorDB and HelixDB were measured on a different machine (Ryzen 7 7800X3D under WSL2) and the results page says those columns are never ranked against the CI columns
- Everything runs single-threaded and through Python bindings; multi-threaded and server deployments are not measured
- Grafeo answered every supported query correctly, while some competitors timed out or returned wrong answers, which the speed rows do not show

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Grafeo answers every benchmark it supports correctly and is among the fastest embedded graph databases
>
> — [github.com/GrafeoDB/grafeo/blob/5e12db57272f132896019858829a2241f44…](https://github.com/GrafeoDB/grafeo/blob/5e12db57272f132896019858829a2241f449afda/README.md)

> | Grafeo | 0.6.3 | CI | aarch64, 16 cores, Linux-6.5.0-1024-aws-aarch64-with-glibc2.35 | 2026-11-16 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | LadybugDB | 0.22.3 | CI | aarch64, 16 cores, Linux-6.5.0-1024-aws-aarch64-with-glibc2.35 | 2026-11-16 | | NeuG | 0.3.1 | CI | aarch64, 16 cores, Linux-6.5.0-1024-aws-aarch64-with-glibc2.35 | 2026-11-16 | | Oxigraph | 0.5.13 | CI | aarch64, 16 cores, Linux-6.5.0-1024-aws-aarch64-with-glibc2.35 | 2026-11-16 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> these columns are budgeted and ranked only among themselves, never against the CI columns
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | LDBC SNB | 2.10 | **1.25** | 2.03 | 5.52 | ⊘ | 5.77 | 3.82 | **3.12** | 70.0 | 10.4 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Aggregation | 14.0 | ⊘ | **4.94** | 11.7 | ⊘ | 8.35 | 5.59 | **2.69** | ⊘ | 11.1 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Property filter with average | 82.6 | ⊘ | **7.99** | 11.6 | ⊘ | 64.5 | 50.9 | **30.6** | ⏱ | 47.1 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Label scan (SPARQL) | **193** | ⊘ | ⊘ | ⊘ | 399 | ⊘ | ⊘ | ⊘ | ⊘ | ⊘ |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | 2-hop | 259 | ⊘ | 189 | **132** | ⊘ | 163 | 102 | **43.2** | ⏱ | 73.6 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | 2-hop (SPARQL) | **1464** | ⊘ | ⊘ | ⊘ | 3313 | ⊘ | ⊘ | ⊘ | ⊘ | ⊘ |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Triangles through a person | **9.34** | ⊘ | 38.4 | 10.9 | ⊘ | ⏱ | ⏱ | 59.3 | ⊘ | **28.3** |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Common friends | **6.18** | ⊘ | 21.9 | 64.9 | ⊘ | 101 | ⏱ | 28.1 | 39.2 | **4.05** |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | Triangles through a person (SPARQL) | 12319 | ⊘ | ⊘ | ⊘ | **2280** | ⊘ | ⊘ | ⊘ | ⊘ | ⊘ |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | IS2 recent messages of a person | 5.16 | ⊘ | 512 | **4.52** | ⊘ | 159 | **2.84** | 7.19 | ⏱ | 8.72 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | IS4 message content | 2.21 | ⊘ | 67.9 | **1.64** | ⊘ | 74.8 | ⏱ | ⏱ | ⏱ | **4.17** |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | BFS | **29.0** | ⏱ | 160 | 52.8 | ⊘ | ⊘ | ⏱ | ⏱ | ⊘ | ⏱ | | WCC | 92.3 | ⏱ | ✗ | **27.4** | ⊘ | ⊘ | ⏱ | **14.9** | ⊘ | 107 |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

> | LDBC SNB, loaded | 93.8 | 63.7 | 124 | **28.8** | ⊘ | 183 | 851 | 434 | 684 | **83.6** |
>
> — [github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337…](https://github.com/GrafeoDB/graph-bench/blob/ae7375ef6ba7bb11eb78ccfef3a337b6f3b758e8/docs/results.md)

</details>
