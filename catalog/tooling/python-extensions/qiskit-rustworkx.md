# rustworkx (graph library for Python, formerly retworkx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, petgraph) with a Python API` · `Apache-2.0` · 🟢 active

> Rust graph library for Python (Qiskit's graph engine); 11-110x faster than NetworkX on shortest paths and 2.6x on graph construction in its 2021 benchmarks.

| | |
|---|---|
| **Beats** | NetworkX 2.6.3 (pure Python); also python-igraph 0.9.6 and graph-tool 2.43 (C/C++) |
| **Claimed result** | Seconds (first measured runs): rome99 all-pairs shortest path length NetworkX 17.13 vs retworkx 0.157; USA-road-d.NY single source NetworkX 0.1118, retworkx 0.0099, graph-tool 0.0062; NY graph creation NetworkX 2.12, retworkx 0.81, igraph 3.21, graph-tool 4.65; subgraph isomorphism si6_b03_m1000.A00 NetworkX 0.3723 vs retworkx 0.000623. Ratios about 110x, 11x, 2.6x and 600x (derived from page data) |
| **Workload** | Build weighted directed graphs from DIMACS road networks (rome99, NY, USA), run Dijkstra single-source and all-pairs shortest path lengths, and VF2 subgraph isomorphism on a standard dataset; 5 runs each. |
| **Metric** | time |
| **Hardware** | Intel Core i7-6900K, 128 GB DDR4-3200 |
| **OS** | Arch Linux, kernel 5.11.14 |
| **Toolchain** | Python 3.9.7; retworkx 0.10.2, networkx 2.6.3, python-igraph 0.9.6, graph-tool 2.43 |
| **Last commit** | 2026-12-04 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install rustworkx |
| **Links** | [repository](https://github.com/Qiskit/rustworkx) · [documentation](https://www.rustworkx.org/) · [benchmark](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/README.md) |

## Verdict

The benchmark repository behind the rustworkx JOSS paper shows retworkx 0.10.2 about 110x faster than NetworkX on all-pairs shortest path lengths (0.157 s vs 17.13 s on rome99), 11x on single-source shortest paths and 2.6x on building the NY road graph, and about 600x on VF2 subgraph isomorphism. It is not the fastest everywhere: graph-tool ran single-source shortest paths 1.6x faster. The numbers are from 2021 versions.

**Why tier A:** First-party (a rustworkx maintainer's benchmark repository), but the scripts, raw CSVs, library versions, CPU, RAM, Python and kernel versions are all published.

## Use it when

- You run graph algorithms (shortest paths, isomorphism, DAG operations) on graphs with thousands of nodes or more from Python
- NetworkX is the bottleneck and you can adapt to an index-based API

## Skip it when

- You need NetworkX's breadth of algorithms or its dict-of-dicts flexibility
- graph-tool is already in your stack: it was faster on single-source shortest paths

## How it is fast

Graphs are petgraph structures with integer node indices and algorithms run entirely in Rust, often in parallel; NetworkX stores graphs as nested Python dicts and runs every algorithm step in the interpreter.

## What it costs

- Integer node indices instead of arbitrary hashable nodes; not a drop-in NetworkX replacement
- A compiled dependency

## Problems with the evidence

- Benchmarks from 2021 (retworkx 0.10.2, NetworkX 2.6.3); both libraries have changed since
- First-party benchmark by a rustworkx maintainer

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> A high-performance, general-purpose graph library for Python, written in Rust.
>
> — [github.com/Qiskit/rustworkx/blob/50c363dd308d3cdf01c75741e3b53447c1…](https://github.com/Qiskit/rustworkx/blob/50c363dd308d3cdf01c75741e3b53447c1874aa3/README.md)

> These were all run on the same environment with an i7-6900k with 128GB of DDR4 3200MHz RAM running Python 3.9.7 from the Arch Linux package repository with Linux kernel 5.11.14-arch1-1.
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/README.md)

> - retworkx 0.10.2 - python-igraph 0.9.6 - networkx 2.6.3 - graph-tool 2.43 (with boost 1.76)
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/README.md)

> All Pairs Shortest Path Length,17.264700889587402,17.13067603111267,17.13478684425354
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/networkx_rome99.gr.csv)

> All Pairs Shortest Path Length,0.19168519973754883,0.16275906562805176,0.15783977508544922
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/retworkx_rome99.gr.csv)

> Creation,2.1281826496124268,2.3567755222320557
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/networkx_USA-road-d.NY.csv)

> Single Source,0.11189103126525879,0.10918235778808594
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/networkx_USA-road-d.NY.csv)

> Creation,0.8145608901977539,0.8237195014953613
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/retworkx_USA-road-d.NY.csv)

> Single Source,0.016088247299194336,0.009912729263305664
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/retworkx_USA-road-d.NY.csv)

> Creation,3.2132339477539062,3.353036880493164
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/igraph_USA-road-d.NY.csv)

> Creation,4.651868104934692,4.659401178359985
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/graph-tool_USA-road-d.NY.csv)

> Single Source,0.012411355972290039,0.006495475769042969,0.006284236907958984
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/graph-tool_USA-road-d.NY.csv)

> si6_b03_m1000.A00,0.37230210304260253
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/networkx_subgraph_iso.csv)

> si6_b03_m1000.A00,0.0006232738494873046
>
> — [github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f9…](https://github.com/mtreinish/retworkx-comparison-benchmarks/blob/8d0252c4f966ec85902d07f3ff80a91e0f2b9dfb/results/retworkx_subgraph_iso.csv)

</details>
