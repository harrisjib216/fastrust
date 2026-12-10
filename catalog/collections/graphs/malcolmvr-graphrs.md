# graphrs (parallel betweenness and closeness centrality, against NetworkX, igraph and graph-tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> NetworkX-style graph library in Rust whose Rayon-parallel centrality runs hundreds of times faster than NetworkX and about 12x faster than igraph on 16 vCPUs, a little behind graph-tool.

| | |
|---|---|
| **Beats** | NetworkX 3.4.2 (pure Python) as the everyday default, with python-igraph 0.11.8 and graph-tool 2.80 (C/C++ cores) for comparison, on weighted betweenness and closeness centrality |
| **Claimed result** | Betweenness centrality, ms, NetworkX / graph-tool / igraph / graphrs: 500 nodes 3,432.6 / 12.5 / 109.2 / 19.9; 2,000 nodes 294,397 / 478 / 8,280 / 670 (graphrs about 440x NetworkX and 12x igraph, 1.4x slower than graph-tool, derived from page data); 10,000 nodes n/a / 17,029 / 285,400 / 21,377. Closeness, 2,000 nodes: 192,494 / 517 / 12,156 / 760 |
| **Workload** | Weighted betweenness and closeness centrality on directed G(n,p) random graphs from 10 to 10,000 nodes, loaded from the same GraphML file in each library |
| **Metric** | Mean wall time in milliseconds over ten runs, excluding graph loading |
| **Hardware** | AWS m5d.4xlarge (16 vCPUs) |
| **Toolchain** | rustc 1.82.0, rayon 1.10.0; Python 3.12.3, NetworkX 3.4.2, graph-tool 2.80, python-igraph 0.11.8 |
| **Last commit** | 2026-08-24 |
| **Platforms** | Any Rust target |
| **Install** | cargo add graphrs |
| **Links** | [repository](https://github.com/malcolmvr/graphrs) · [documentation](https://docs.rs/graphrs) · [benchmark](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md) |

## Verdict

The project's own conclusion is modest and matches its table: graphrs beats igraph at every size from 100 nodes up (for example 670 vs 8,280 ms betweenness at 2,000 nodes) and stays close to, but mostly behind, graph-tool (670 vs 478 ms). Against NetworkX the gap is two to three orders of magnitude (294,397 vs 670 ms, about 440x, derived from page data), but graphrs ran on 16 vCPUs with Rayon while NetworkX and igraph run single-threaded, so much of that is parallelism.

**Why tier A:** First-party, but performance.md states rustc and every library version, the AWS instance, the graph generator and seed, the timing code for each library, and ten runs per method. The graph files and full harness are not committed.

## Use it when

- Rust code that needs NetworkX-like graph algorithms (centrality, shortest paths, community detection) with parallel all-pairs work
- Graphs of hundreds to tens of thousands of nodes where NetworkX centrality takes minutes

## Skip it when

- You already use graph-tool, which was as fast or faster at most sizes in this table
- Single-core or very small graphs: at 10 nodes igraph matched or beat it

## How it is fast

Compiled Brandes-style Dijkstra sweeps from each source node, run in parallel across sources with Rayon, instead of NetworkX's interpreted single-threaded loops.

## What it costs

- Smaller algorithm coverage and ecosystem than NetworkX or igraph; Rust-only API

## Problems with the evidence

- First-party numbers on one 16-vCPU cloud instance; graphrs and graph-tool are parallel while NetworkX and igraph are single-threaded
- No NetworkX numbers beyond 2,000 nodes
- The versions table lists graphrs 1.0.0, while the published crate is at 0.12; the measurement date is not given
- The 10,000-node row lists only 10,157 edges yet takes longer than the 499,205-edge row, which the page does not explain

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | rustc                  | 1.82.0  | | graphrs                | 1.0.0   | | rayon                  | 1.10.0  | | Python                 | 3.12.3  | | NetworkX               | 3.4.2   | | graph-tool             | 2.80    | | igraph (python-igraph) | 0.11.8  |
>
> — [github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19b…](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md)

> Each method was executed ten times so that the mean and the standard deviation could be computed. The testing was done on an AWS m5d.4xlarge server, which has 16 vCPUs.
>
> — [github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19b…](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md)

> | 500 / 12,605            | 3,432.6  | 12.5       | 109.2   | 19.9    | | 2,000 / 199,702         | 294,397  | 478        | 8,280   | 670     | | 5,000 / 499,205         | n/a      | 3,410      | 61,919  | 4,474   | | 10,000 / 10,157         | n/a      | 17,029     | 285,400 | 21,377  |
>
> — [github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19b…](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md)

> | 2,000 / 199,702         | 192,494  | 517        | 12,156  | 760     |
>
> — [github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19b…](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md)

> `graphrs` meets or exceeds igraph's performance on small graphs and gets close to graph-tool's performance on large graphs.
>
> — [github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19b…](https://github.com/malcolmvr/graphrs/blob/1cddb87eb47cae5e7bfd6112dc321b19bcf31c56/performance.md)

</details>
