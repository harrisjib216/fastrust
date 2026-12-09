# ultragraph (DeepCausality's CSR graph library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Graph library whose builder freezes into a dual CSR layout; up to 1,358x faster than its own petgraph-MatrixGraph predecessor, never compared with petgraph's list or CSR types.

| | |
|---|---|
| **Beats** | ultragraph 0.5's petgraph MatrixGraph (dense adjacency matrix) storage, used by DeepCausality's reasoning algorithms |
| **Claimed result** | Before (MatrixGraph) vs after (CsmGraph): small_linear_graph_reason_all_causes 2.760 µs vs 78.79 ns (~35x), medium_linear_graph_reason_all_causes 509.940 µs vs 5.23 µs (~97x), large_linear_graph_reason_all_causes 70.221 ms vs 51.70 µs (~1,358x), large_linear_graph_reason_shortest_path 35.424 ms vs 43.80 µs (~808x), small_linear_graph_reason_shortest_path 1.690 µs vs 120.19 ns (~14x). Average across cases: ~300x. Sizes: SMALL = 10, MEDIUM = 1,000, LARGE = 10,000 nodes |
| **Workload** | DeepCausality causal reasoning (evaluate all causes, a subgraph from a cause, shortest path) over linear and multi-layer graphs of 10, 1,000 and 10,000 nodes |
| **Metric** | time (Criterion) |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Measured** | 2025-07-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ultragraph |
| **Links** | [repository](https://github.com/deepcausality-rs/deep_causality) · [documentation](https://docs.rs/ultragraph) · [benchmark](https://deepcausality.com/blog/announcement-ultragraph-0-8) |

## Verdict

The 14x to 1,358x gains are real for DeepCausality, but they compare the new frozen CSR graph against petgraph's MatrixGraph, an adjacency matrix whose neighbour scans cost O(V) per node, on linear chains of up to 10,000 nodes. Nothing was measured against petgraph's adjacency-list Graph or its Csr type, which already avoid that cost, so the headline says more about the old storage choice than about petgraph.

**Why tier C:** First-party; the Criterion benches are in the repository, but the post gives only "Apple" hardware and no toolchain, and the old engine's numbers come from earlier code.

## Use it when

- You build a graph once and then run many traversals, reachability or shortest-path queries on it
- You need fast backward (inbound) edge traversal as well as forward

## Skip it when

- You already use petgraph's Graph, StableGraph or Csr, which the benchmark did not measure
- The graph changes between every query, since each freeze() costs about 75 ms for 1M nodes and 5M edges

## How it is fast

freeze() converts the graph into two compressed sparse row structures (forward and backward edges) with struct-of-arrays target and weight vectors, so traversals read a node's neighbours as one contiguous slice instead of scanning a row of an adjacency matrix.

## What it costs

- Two representations: mutations need unfreeze() and another freeze()
- Storing both forward and backward CSR uses more memory than forward-only CSR

## Problems with the evidence

- The baseline is petgraph's MatrixGraph, chosen by the old ultragraph, not petgraph's usual adjacency-list types
- Linear chain graphs by design ("best case scenario" in the post); other shapes will differ
- The "1,300x" headline is the largest single case; the post's own average is ~300x

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> previous petgraph-based foundation could not keep up any longer
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> The impact of the new dual-state architecture is most visible when comparing the new CsmGraph implementation against our previous MatrixGraph-based engine.
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> small_linear_graph_reason_all_causes 2.760 µs 78.79 ns ~35x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> small_linear_graph_reason_shortest_path 1.690 µs 120.19 ns ~14x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> medium_linear_graph_reason_all_causes 509.940 µs 5.23 µs ~97x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> large_linear_graph_reason_all_causes 70.221 ms 51.70 µs ~1,358x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> large_linear_graph_reason_shortest_path 35.424 ms 43.80 µs ~808x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> Average Speedup across all use cases: ~300x
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> SMALL = 10; MEDIUM = 1,000; LARGE = 10,000;
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> this uses a linear graph as base line by purpose to estimate the best case scenario.
>
> — [deepcausality.com/blog/announcement-ultragraph-0-8](https://deepcausality.com/blog/announcement-ultragraph-0-8)

> use petgraph::matrix_graph::MatrixGraph;
>
> — [docs.rs/crate/ultragraph/0.5.6/source/src/storage/matrix_graph/mod.rs](https://docs.rs/crate/ultragraph/0.5.6/source/src/storage/matrix_graph/mod.rs)

> | **Lifecycle**   | Small | `freeze` (1k nodes, 999 edges)               | **~42 µs**  | ~23,800 freezes/sec      |
>
> — [github.com/deepcausality-rs/deep_causality/blob/b6869513cd5e521762d…](https://github.com/deepcausality-rs/deep_causality/blob/b6869513cd5e521762de353d7195e90246795da7/ultragraph/README.md)

> |                 | Large | `freeze` (1M nodes, 5M edges)                | **~75 ms**  | ~13 freezes/sec          |
>
> — [github.com/deepcausality-rs/deep_causality/blob/b6869513cd5e521762d…](https://github.com/deepcausality-rs/deep_causality/blob/b6869513cd5e521762de353d7195e90246795da7/ultragraph/README.md)

</details>
