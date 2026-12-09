# FrankenNetworkX (Rust-backed NetworkX-compatible graph library for Python, against NetworkX)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT with an OpenAI/Anthropic rider (custom terms)` · 🟢 active

> Rust port of NetworkX that keeps its API and tie-breaks: whole analysis jobs 1.1-2.2x faster, single kernels up to 194x, with its losses listed.

| | |
|---|---|
| **Beats** | NetworkX 3.6.1 (pure Python), run live in the same process |
| **Claimed result** | Whole jobs vs NetworkX 3.6.1, 1,000 / 5,000 / 10,000 nodes: rich-club analysis 2.1765× / 1.8585× / 1.8392×; collaboration cohesion 1.4898× / 1.3232× / 1.2039×. Kernels: closeness_centrality 194.3093× (n=220), pagerank 2.6361×. Losses: backend mode with conversion cache off 0.026–0.40× |
| **Workload** | Five whole-job pipelines on induced prefixes of the SNAP ca-AstroPh graph (1,000-10,000 nodes) plus per-algorithm gates on random graphs of 200-50,000 nodes |
| **Metric** | NetworkX wall time divided by FrankenNetworkX wall time (median, bootstrap CI) |
| **OS** | Linux |
| **Toolchain** | franken-networkx 0.4.x ABI3 wheels; NetworkX 3.6.1 |
| **Measured** | 2026-07-29 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python 3.10+ ABI3 wheels for Linux, macOS and Windows |
| **Install** | pip install franken-networkx |
| **Links** | [repository](https://github.com/Dicklesworthstone/franken_networkx) · [benchmark](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md) |

## Verdict

On five whole-job pipelines over the SNAP Astro Physics collaboration graph (load, analyse, subgraph, export) it finished 1.1-2.2x sooner than NetworkX, with byte-identical output, and individual kernels gain 1.3x (pagerank 2.6x) to 194x (closeness centrality on a 220-node graph). The README also lists where it loses: tiny graphs, multigraph accessors, attributed-graph memory (3.4x NetworkX's RSS) and backend mode with the conversion cache off (0.026-0.40x). Graph-native libraries such as igraph or rustworkx remain faster for raw throughput, as the README says.

**Why tier C:** First-party; the harness (scripts/perf_harness.py) is public, outputs are checked byte-for-byte and each run carries A/A null controls and bootstrap CIs, but the machine is identified only by a hostname and the CPU and Python version are not stated.

## Use it when

- An existing NetworkX codebase spends its time in centrality, cores, clustering or shortest-path calls on graphs of thousands of nodes or more
- You need NetworkX-identical results and can't rewrite for igraph or rustworkx

## Skip it when

- Graphs under about 50 nodes, where call overhead makes it slower
- Heavily attributed graphs where memory matters (3.4x NetworkX's RSS)
- You only need one algorithm as fast as possible: igraph or rustworkx are likely faster

## How it is fast

Graph algorithms are ported to Rust and run on dense integer node indices with byte-array visited sets and CSR adjacency, releasing the GIL, while the Python layer reproduces NetworkX's iteration order, tie-breaks and exceptions; it can also be registered as a NetworkX backend so nx.* calls dispatch to it.

## What it costs

- Edge attributes are stored twice, raising memory use

## Problems with the evidence

- Whole-job gains (1.1-2.2x) are far smaller than the per-kernel headline figures
- Machine named only as a hostname; CPU and Python version not stated
- Backend mode on plain nx graphs can be much slower until the conversion cache warms
- Custom licence rider restricts some AI-company use

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> NetworkX 3.6.1 and FNX run in one pinned invocation for 21 alternating-order rounds, with exact complete-output bytes, loaded-ELF identity, and separate NetworkX/NetworkX and FNX/FNX nulls.
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> The inputs contain 1,000 / 13,410, 5,000 / 77,598, and 10,000 / 143,680 nodes/edges.
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> | Collaboration cohesion: load → components/core → cohort subgraph → export | **1.4898×** | **1.3232×** | **1.2039×** |
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> | Rich-club analysis: load → rich-club/onion layers → leader subgraph → export | **2.1765×** | **1.8585×** | **1.8392×** |
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> | closeness_centrality | **194.3093× faster** | Native multi-source BFS; n=220 / m=900 |
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> | pagerank | **2.6361× faster** |
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> | Backend mode on an nx graph, conversion cache off | **0.026–0.40×** for cheap kernels |
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> Analytics kernels are where fnx wins (the per-family table above ranges from about 1.3× to 194×; whole jobs 1.1–2.2×). The class core and the backend boundary are where it loses.
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

> igraph or graph-tool or a GPU library may beat fnx on raw throughput for that single call.
>
> — [github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea562…](https://github.com/Dicklesworthstone/franken_networkx/blob/cf57d7ea372ea5629f18db1d9f95d4f0c2e271f2/README.md)

</details>
