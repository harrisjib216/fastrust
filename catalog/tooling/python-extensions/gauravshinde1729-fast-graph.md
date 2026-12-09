# fast_graph / graphrs (Rust adjacency-list graph with BFS for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Minimal Rust graph for Python whose BFS returns the visit order about 88x faster than networkx; rustworkx builds as fast and covers far more.

| | |
|---|---|
| **Beats** | networkx (rustworkx also measured) |
| **Claimed result** | 100k nodes / 500k edges: build 3.92 s (networkx) vs 0.14 s (rustworkx) vs 0.17 s; BFS 1.68 s vs 0.69 s vs 0.019 s |
| **Workload** | Build an undirected graph from a seeded de-duplicated edge list, then a full BFS from node 0 |
| **Metric** | Median seconds of 5 runs |
| **Hardware** | Docker on Linux x86_64 (CPU not stated) |
| **OS** | Linux |
| **Last commit** | 2026-11-27 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install graphrs |
| **Links** | [repository](https://github.com/gauravshinde1729/fast-graph) · [documentation](https://pypi.org/project/graphrs/) · [benchmark](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/README.md#benchmark-against-networkx-on-your-machine) |

## Verdict

On a seeded 100k-node, 500k-edge graph the sample run shows 3.92 s vs 0.17 s to build and 1.68 s vs 0.019 s for a full BFS against networkx, and the script checks that every library visits the same nodes. Against rustworkx, the established Rust-backed option, build is slightly slower (0.17 vs 0.14 s); the BFS gap there (0.69 vs 0.019 s) is inflated because the rustworkx lane drives bfs_search with a Python visitor callback per tree edge, while fast_graph returns the order as one Vec. The library covers only construction, degree and BFS.

**Why tier C:** First-party sample run with the benchmark script shipped in the package; the machine is only 'Docker, Linux x86_64' and versions are not stated.

## Use it when

- You only need fast construction and BFS order over large integer-labelled graphs

## Skip it when

- You need other algorithms: use rustworkx or networkx

## How it is fast

Integer-indexed adjacency lists in Rust; BFS runs without the GIL and hands back a single list of node ids instead of yielding Python edge tuples.

## What it costs

- Very small API: build, degree and BFS only

## Problems with the evidence

- rustworkx BFS measured through a Python visitor callback
- Single sample run in Docker

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | networkx   | 3.92      | 1.68    | | rustworkx  | 0.14      | 0.69    | | fast_graph | 0.17      | 0.019   |
>
> — [github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57f…](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/README.md)

> Sample (Docker, Linux x86_64, 100k nodes / 500k edges):
>
> — [github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57f…](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/README.md)

> The script first checks that all libraries reach the same nodes
>
> — [github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57f…](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/README.md)

> def bfs_rx(g):     visitor = _Collect()     rx.bfs_search(g, [0], visitor)
>
> — [github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57f…](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/python/fast_graph/bench.py)

> Ok(py.allow_threads(|| algos::bfs::bfs(adj, s)))
>
> — [github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57f…](https://github.com/gauravshinde1729/fast-graph/blob/254d029d1a133c09df5c57faca1c7812a8eba803/src/lib.rs)

</details>
