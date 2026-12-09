# Ensmallen / GRAPE (Rust graph processing and random-walk embedding for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust with Python bindings (GRAPE combines Ensmallen with the Python Embiggen package)` · `MIT` · 🟡 stale

> Rust graph loading, random walks and node2vec behind the GRAPE Python library; one to four orders of magnitude faster than Python graph libraries in its paper's charts.

| | |
|---|---|
| **Beats** | Python graph and node-embedding libraries: NetworkX, iGraph and CSRGraph for loading; PecanPy, CSRGraph (Numba), Node2Vec and GraphEmbedding for random walks; PecanPy, NodeVectors, SNAP, FastNode2Vec and PyTorch Geometric for node2vec embedding |
| **Claimed result** | Random walks: one to four orders of magnitude faster and smaller than the compared libraries (chart only). ClueWeb09 (1.7 billion nodes, 8 billion edges) loaded in less than 10 minutes with about 60 GB; other libraries could not load it. CTD node2vec: competitors out of time or out of 64 GB, GRAPE 54 MB |
| **Workload** | Loading 44 real-world graphs from thousands to billions of edges; one 100-step first- and second-order random walk from every node; node2vec (SkipGram/CBOW) embedding plus edge prediction on CTD, PheKnowLator and Wikipedia graphs with 10 holdouts. |
| **Metric** | time and peak memory |
| **Hardware** | Embedding experiments: Google Cloud VM with 64 cores (N1, Intel Haswell); loading and random-walk hardware not stated in the text |
| **Measured** | 2023-05 |
| **Last commit** | 2025-09-29 |
| **Platforms** | Python wheels for Linux, macOS and Windows |
| **Install** | pip install grape (or pip install ensmallen for the graph library alone) |
| **Links** | [repository](https://github.com/AnacletoLAB/ensmallen) · [documentation](https://github.com/AnacletoLAB/grape) · [benchmark](https://arxiv.org/html/2110.06196v3) |

## Verdict

The GRAPE paper (Nature Computational Science 2023) claims one to four orders of magnitude better time and memory than these libraries for random walks, but the per-graph comparisons over 44 graphs are only in log-log figures. The concrete text results are about scale rather than ratios: GRAPE loads ClueWeb09 (1.7 billion nodes, 8 billion edges) in under 10 minutes with about 60 GB where the other libraries could not load it, and on the CTD graph the competing node2vec libraries went out of time or out of 64 GB of memory while GRAPE needed 54 MB. The direction is credible for Rust with succinct data structures against Python and Numba code, but the ratios cannot be checked from the text, hardware for the loading and walk benchmarks is not stated, and the measurements date from 2021-2023.

**Why tier D:** First-party, with speedups shown only in charts; the text gives scale results and the embedding experiments' cloud VM, but no toolchain or library versions.

## Use it when

- Random-walk embeddings (node2vec, DeepWalk) on graphs too large for NetworkX- or Numba-based libraries
- Loading billion-edge graphs on a single machine

## Skip it when

- Small graphs where NetworkX's breadth of algorithms matters more than speed
- GNN training pipelines already built on PyTorch Geometric or DGL

## How it is fast

Graphs are stored in Elias-Fano compressed (quasi-succinct) adjacency structures, random walks run multithreaded with SIMD and dispatch to one of 8 specialized node2vec samplers based on parameters and weights, and an approximate sub-sampling walk avoids alias tables on very high-degree nodes.

## What it costs

- Large compiled wheels with a broad API surface
- Approximate random walks trade exactness for speed on high-degree nodes

## Problems with the evidence

- First-party; ratios are only in charts
- Competing libraries are Python or Numba implementations; no comparison against C++ graph engines
- 2021-2023 measurements; the GRAPE repository has not changed since February 2024

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> GRAPE outperforms state-of-the-art libraries by one to four orders of magnitude in the computation of RWs, both in terms of empirical computational time and space requirements
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> GRAPE loads the ClueWeb09 graph ( 1.7 1.7 billion of nodes and 8 billion of undirected edges) in less than 10 10 minutes and requires about 60
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> whereas the other libraries were not able to load this graph.
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> Indeed NodeVectors exceeded the time computation limit, while SNAP , Node2Vec , GraphEmbedding , and PyTorch Geometric went out of memory in the embedding phase, exceeding the available RAM memory ( 64
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> while GRAPE only required 54
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> Further speed-up of second-order RW computation is obtained by dispatching one of the 8 8 optimized implementations of Node2Vec sampling
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> using a Google Cloud VM with 64 cores and N1 Cpus with Intel Haswell micro-architecture
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> Figure 2 : Experimental comparison of GRAPE with state-of-the-art graph processing libraries across 44 44 graphs.
>
> — [arxiv.org/html/2110.06196v3](https://arxiv.org/html/2110.06196v3)

> Ensmallen is the Rust/Python high-performance graph processing submodule of the `🍇 GRAPE <https://github.com/AnacletoLAB/grape>`_ library.
>
> — [github.com/AnacletoLAB/ensmallen/blob/bbcf0c4fcb2dc8a817245c5be4081…](https://github.com/AnacletoLAB/ensmallen/blob/bbcf0c4fcb2dc8a817245c5be4081bab8a9cf558/README.rst)

</details>
