# Cleora / pycleora (graph and hypergraph embeddings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with Python bindings (PyO3)` · `MIT` · 🟢 active

> Graph embeddings by iterated neighbour averaging in Rust: 1.4 s on ogbn-arxiv against 10.0 s for the fastest baseline and 17.4 min for DeepWalk.

| | |
|---|---|
| **Beats** | Reference implementations of DeepWalk, node2vec, ProNE, FastRP and RandNE (and pycleora 3.2) |
| **Claimed result** | ogbn-arxiv: Cleora 1.4 s vs RandNE 10.0 s, FastRP 13.1 s, ProNE 2.9 min, DeepWalk 17.4 min, node2vec 18.1 min; Yelp: 7.8 s vs RandNE 53.6 s, DeepWalk 97.1 min; README: "7 times faster than the fastest baseline and 700 times faster than DeepWalk"; one iteration on 12 million edges 0.74 s for pycleora 4.0.0 vs 5.39 s for 3.2.1 on 24 threads |
| **Workload** | Embedding whole graphs (Cora to Yelp) at 1024 dimensions, one method at a time; an R-MAT graph of 0.6 million nodes and 12 million edges for the per-iteration kernel |
| **Metric** | time to embed (median of three runs), peak memory |
| **Hardware** | 24-thread laptop (kernel table: Intel Core Ultra 9 275HX; also Apple M4 Mac mini) |
| **Last commit** | 2026-11-19 |
| **Platforms** | Linux, macOS, Windows (Python 3.10+) |
| **Install** | pip install pycleora (the cleora crate on crates.io is the older 1.x command-line release) |
| **Links** | [repository](https://github.com/Synerise/cleora) · [documentation](https://docs.rs/cleora) · [benchmark](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md) |

## Verdict

The time table backs the headline: ogbn-arxiv at 1024 dimensions takes 1.4 s against 10.0 s for RandNE, the fastest baseline (about 7x), and 17.4 min for DeepWalk (about 750x, derived from page data); on Yelp 7.8 s against 53.6 s and 97.1 min. The README also reports accuracy alongside speed, and it notes that the baselines run their reference implementations rather than its own NumPy versions.

**Why tier A:** First-party, but the benchmark scripts are in the repository, the runs are medians of three on a stated 24-thread machine, and the kernel benchmark names the CPUs (Intel Core Ultra 9 275HX, Apple M4).

## Use it when

- Embedding large graphs or hypergraphs (baskets, sessions) on CPU
- You need deterministic embeddings without tuning learning rates or epochs

## Skip it when

- You need inductive GNN features learned end-to-end with labels

## How it is fast

No random walks or SGD: each iteration multiplies the embedding matrix by the normalised adjacency, processed in 16-column blocks so random reads stay in cache, with work split by matrix entries across threads.

## What it costs

- Embeddings follow from graph structure (and optional features) only; quality depends on the number of iterations

## Problems with the evidence

- First-party benchmark; baselines are run by the authors
- The crates.io crate (created 2023) is the old 1.x CLI; current development is the pycleora Python package
- No OS or toolchain stated for the time table

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> dimensions in 1.4 seconds on a laptop CPU: 7 times faster than the fastest baseline and 700 times faster than DeepWalk
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> Time to embed the whole graph at 1024 dimensions, one method at a time on an idle 24-thread machine (median of three runs; single runs for the longest ones):
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> | Dataset | Cleora | pycleora 3.2 default | DeepWalk | node2vec | Walklets | NetMF | GraRep | HOPE | ProNE | FastRP | RandNE |
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> | ogbn-arxiv | **1.4 s** | 1.8 min | 17.4 min | 18.1 min | n/a (size) | n/a (size) | n/a (size) | n/a (size) | 2.9 min | 13.1 s | 10.0 s |
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> | Yelp | **7.8 s** | 4.2 min | 97.1 min | 99.8 min | n/a (size) | n/a (size) | n/a (size) | n/a (size) | 13.1 min | 67.7 s | 53.6 s |
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> | Intel Core Ultra 9 275HX (24 threads) | 3.2.1 | 24 | 17.8 s | 5.39 s |
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> | | 4.0.0 | 24 | 1.19 s | 0.74 s |
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> 0.6 million nodes, 12 million edges, 1024 dimensions; best of three runs:
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

> The algorithms in `pycleora.algorithms` are convenience implementations. The benchmark on this page does not use them: it runs the reference implementations.
>
> — [github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d…](https://github.com/Synerise/cleora/blob/5b0c11d7ac9cb9d81be8a88d696b4797e3d628fd/README.md)

</details>
