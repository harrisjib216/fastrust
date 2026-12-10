# rust-graph (all_pairs_dijkstra_path_length for Python, against NetworkX)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python bindings via PyO3)` · `Apache-2.0` · 🟢 active

> Single-function Rust replacement for NetworkX's all_pairs_dijkstra_path_length with a cutoff: 12-23x faster on three machines, about 7x of it without multithreading.

| | |
|---|---|
| **Beats** | NetworkX's all_pairs_dijkstra_path_length with a distance cutoff, on the same protein-surface mesh graph |
| **Claimed result** | MacBook Pro (M1): networkx 4.45 s vs rust-graph 0.19 s (23x); Ryzen R7 5800H: 6.83 s vs 0.57 s (12x), without rayon 7.12 s vs 1.04 s; AMD EPYC 7V13: 6.14 s vs 0.41 s (15x) |
| **Workload** | All-pairs Dijkstra shortest-path lengths with a cutoff radius of 12 over a weighted graph built from a protein surface mesh (PLY file), returning dict-of-dicts distances to Python |
| **Metric** | Wall time for one all-pairs run (time.time()) |
| **Hardware** | Apple M1 MacBook Pro; AMD Ryzen 7 5800H (8 cores); AMD EPYC 7V13 (48 cores) Azure VM |
| **Toolchain** | Not stated |
| **Last commit** | 2026-04-23 |
| **Platforms** | Python wheels from PyPI |
| **Install** | pip install rust-graph |
| **Links** | [repository](https://github.com/deargen/rust-graph) · [benchmark](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md) |

## Verdict

The README's ">10x faster than networkx" holds on all three machines it reports (23x on an M1, 12x on a Ryzen 7 5800H, 15x on an EPYC 7V13), with results asserted equal to NetworkX's. The author also reports that without Rayon the Ryzen speedup drops to about 7x (7.12 s vs 1.04 s), so roughly half of the gain is multithreading; the Rust timing includes building its graph from the edge list while NetworkX's excludes graph construction, which if anything understates the gap.

**Why tier C:** First-party; the benchmark script is in the repository and the CPUs are named, but each figure is a single time.time() run on one mesh, and NetworkX, Python and rustc versions are not stated.

## Use it when

- You call NetworkX all_pairs_dijkstra_path_length with a cutoff on mesh or molecular graphs and it dominates runtime

## Skip it when

- You need any other graph algorithm: this is the only function implemented
- rustworkx or igraph already cover your algorithm and you do not need the cutoff parameter

## How it is fast

Runs one compiled Dijkstra per source node over an adjacency list built from the edge list, in parallel across sources with Rayon, and returns the nested distance dictionaries in one call instead of NetworkX's Python generator of per-node dicts.

## What it costs

- One function; inputs must be given as a weighted edge list rather than a NetworkX graph

## Problems with the evidence

- Single run per machine on one input mesh; no library versions
- About half of the speedup is Rayon parallelism (6.8x single-threaded on the Ryzen, derived from page data)
- The author found rustworkx unsuitable (no cutoff, slow conversion of lazy results), so it was not timed

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> ### MacBook Pro (M1)  23x as fast as `networkx`:  ``` networkx Dijkstra took 4.45 s rust-graph Dijkstra took 0.19 s ```
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> 12x as fast as `networkx`:  ``` networkx Dijkstra took 6.83 s rust-graph Dijkstra took 0.57 s ```
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> If not using rayon parallelism, it's twice as slow:  ``` networkx Dijkstra took 7.12 s rust-graph Dijkstra took 1.04 s ```
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> 15x as fast as `networkx`:  ``` networkx Dijkstra took 6.14 s rust-graph Dijkstra took 0.41 s ```
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> ### Azure server (AMD EPYC 7V13 64-Core Processor)
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> ### Personal laptop (AMD Ryzen R7 5800H (8 cores, 20MB total cache, 3.2 GHz, boost up to 4.4 GHz))
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> Graph algorithms implemented in Rust, available as a Python package. >10x faster than `networkx`.
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/README.md)

> radius = 12.0
>
> — [github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016d…](https://github.com/deargen/rust-graph/blob/2cdbc3a6b861f2e273b4526e5a93016df9b65049/tools/benchmark.py)

</details>
