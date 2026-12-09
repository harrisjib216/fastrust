# annsearchR (approximate nearest-neighbour search for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust ANN indexes (HNSW, Annoy, NN-Descent, IVF) for R: about 2x RcppHNSW's queries/s at equal recall and a 1M-cell kNN graph in 4.6-8.5 s vs RcppAnnoy's 62 s.

| | |
|---|---|
| **Beats** | RcppHNSW (hnswlib), RcppAnnoy (Annoy, which Seurat's FindNeighbors uses), rnndescent and BiocNeighbors |
| **Claimed result** | Queries/s at recall@10 0.90 / 0.95 / 0.99, Apple M1 Max. Fashion-MNIST, 10 threads: HNSW annsearchR 88,496 / 64,516 / 43,290 vs RcppHNSW 42,017 / 30,120 / 19,724; NN-Descent 99,010 vs rnndescent 16,103 at 0.90; Annoy 22,272 vs RcppAnnoy (threaded) 11,534. Fashion-MNIST, 1 thread: HNSW 23,923 vs 5,764. SIFT-128, 10 threads: NN-Descent 108,696 vs 1,715. Tahoe 1M cells, seconds to the k = 15 graph at recall 0.90: annsearchR Annoy 8.5, NN-Descent 4.6, RcppAnnoy (threaded) 62.4 |
| **Workload** | ann-benchmarks Fashion-MNIST (60,000 × 784) and SIFT-128 (1,000,000 × 128) with 10,000 held-out queries, k = 10, Euclidean; build once at matched parameters (HNSW M = 16, ef_construction = 200; Annoy 50 trees) and sweep the search knob; plus a full k = 15 graph over 500k and 1M Tahoe-100M cells on 32 PCs. |
| **Metric** | throughput |
| **Hardware** | Apple M1 Max, 10 cores (8 performance, 2 efficiency) |
| **OS** | macOS |
| **Toolchain** | annsearchR 0.4.0 (ann-search-rs 0.14.0) |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-06 |
| **Platforms** | CRAN package (binaries for Windows and macOS; Linux builds from source with rustc 1.90+); r-universe binaries |
| **Install** | install.packages("annsearchR") |
| **Links** | [repository](https://github.com/bixverse/annsearchR) · [documentation](https://bixverse.github.io/annsearchR/) · [benchmark](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd) |

## Verdict

At matched build parameters and equal recall@10 on Fashion-MNIST and SIFT-128, annsearchR's HNSW reaches about twice RcppHNSW's queries per second on 10 threads (88,496 vs 42,017 at recall 0.90 on Fashion-MNIST) and 3.8-4.2x on one thread, its NN-Descent is 6x (Fashion-MNIST) to 63x (SIFT) rnndescent at recall 0.90, and its Annoy beats RcppAnnoy run through a threaded search. For single-cell work, the full 15-NN graph over 1M cells takes 8.5 s with its Annoy and 4.6 s with NN-Descent against 62.4 s for RcppAnnoy at recall 0.90. The article flags its own limits: one run per point, repeats agreeing within 5-16%, so small gaps are ties.

**Why tier C:** First-party; scripts and per-point CSVs are in the repository and the machine and package version are stated, but R and competitor versions are not, and each point is a single timed run.

## Use it when

- Building kNN graphs for single-cell UMAP and clustering, where the Annoy step in Seurat-style pipelines dominates
- Repeated nearest-neighbour queries against a large in-memory index from R

## Skip it when

- Small datasets, where exact search with any package is fast enough

## How it is fast

Index building and search run in the ann-search-rs crate across threads, with the index kept in memory behind an R6 object, so there is no per-query trip through R. RcppAnnoy builds its trees on one thread and has no threaded query of its own, and BiocNeighbors builds its HNSW, Annoy and KMKNN indices single-threaded.

## What it costs

- Indexes live in memory in an R6 object rather than in a file-backed format
- On Linux, CRAN installs build from source and need rustc 1.90 or newer

## Problems with the evidence

- First-party, one machine, one timed run per point; the article treats gaps within 5-16% as ties
- RcppHNSW gains more from extra threads, so the multi-threaded gap (2x) is smaller than single-threaded (3.8-4.2x)

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> At equal recall on the [ann-benchmarks](https://ann-benchmarks.com) datasets, annsearchR's HNSW runs about 2x the queries per second of RcppHNSW with 10 threads and 3.8 to 4.2x on one thread. NN-Descent is 6 to 63x faster than rnndescent and Annoy 1.5 to 3.7x faster than RcppAnnoy.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/README.md)

> ### SIFT-128, 10 threads
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> recall@10 of 0.90, 0.95 and 0.99.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> * **Machine:** Apple M1 Max, 10 cores (8 performance, 2 efficiency), macOS.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> These are numbers from one machine on one day with annsearchR 0.4.0 (ann-search-rs 0.14.0)
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | hnsw | **annsearchR** | 3.6 | 88,496 | 64,516 | 43,290 | | hnsw | RcppHNSW | 8.7 | 42,017 | 30,120 | 19,724 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | nndescent | **annsearchR** | 1.9 | 99,010 | 82,645 | 34,483 | | nndescent | rnndescent | 14.7 | 16,103 | 14,948 | 11,403 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | annoy | **annsearchR** | 1.7 | 22,272 | 22,272 | 11,148 | | annoy | RcppAnnoy (threaded) | 16.3 | 11,534 | 5,974 | 3,453 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | hnsw | **annsearchR** | 16.2 | 23,923 | 16,611 | 10,493 | | hnsw | RcppHNSW | 66.1 | 5,764 | 4,114 | 2,769 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | nndescent | **annsearchR** | 17.8 | 108,696 | 53,763 | 13,812 | | nndescent | rnndescent | 197.9 | 1,715 | 1,511 | 1,511 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> RcppAnnoy needs 62 s for the   1M graph at recall 0.90, most of it the single-threaded build. annsearchR's   own Annoy gets there in 8.5 s.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> **NN-Descent is the no-brainer.** 0.995 recall in 4.6 s at 1M, nothing to   tune.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> | annoy | RcppAnnoy (threaded) | 25.4 | 28.5 | 35.5 | 62.4 | 78.8 | 101.3 |
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> * **Settings:** k = 15, Euclidean distance, 10 threads, same machine and same   build parameters as above.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

> Two repeat runs of the Fashion-MNIST sweep agreed within about 5% for most points, but one rnndescent point moved 1.5x between runs.
>
> — [github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf791…](https://github.com/bixverse/annsearchR/blob/746862f58b18f0bcd9361d04eebf79129b314548/vignettes/articles/benchmarks.qmd)

</details>
