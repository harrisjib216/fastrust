# fast-hnsw

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust HNSW index that inserts and searches 1.4x to 3.7x faster than hnsw_rs single-threaded, at the cost of much lower recall than rust-cv's hnsw on larger high-dimensional sets.

| | |
|---|---|
| **Beats** | hnsw_rs 0.3.x (the most-downloaded pure-Rust HNSW crate) and rust-cv's hnsw 0.11, single-threaded |
| **Claimed result** | ef=200, M=16, ef_construction=200, K=10, L2: search at n=50k, dim=128 1 836 vs 864 queries/s for hnsw_rs (2.12×) and 491 for hnsw 0.11 (3.74×); insert at n=50k, dim=128 2 241 vs 1 045 vectors/s (2.14×) and 733 (3.06×); n=10k, dim=32 search 7 999 vs 2 990 (2.68×) and 2 588 (3.09×). Recall@10 at n=50k, dim=128: 78.0% vs 75.2% for hnsw_rs and 93.2% for hnsw 0.11; at n=10k, dim=128: 95.6% vs 93.6% and 98.7%. |
| **Workload** | Single-threaded build and query of HNSW indexes over synthetic f32 vectors (n from 1k to 50k, dim 32 or 128), M=16, ef_construction=200, K=10, 500 queries, recall against brute-force exact L2. |
| **Metric** | throughput (inserts/s, queries/s); recall@10 |
| **Toolchain** | release build; rustc version not stated |
| **Last commit** | 2026-08-08 |
| **Platforms** | All Rust targets; MSRV 1.85 |
| **Install** | cargo add fast-hnsw |
| **Links** | [repository](https://github.com/nataliyakosmyna/fast-hnsw) · [documentation](https://docs.rs/fast-hnsw) · [benchmark](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md) |

## Verdict

Insert and search throughput are 1.4x to 3.7x higher than hnsw_rs and hnsw at ef=200 across five synthetic workloads, with slightly better recall than hnsw_rs. But at 10k and 50k vectors of dimension 128 its default pruning loses 3.1 and 15.2 recall points to rust-cv's hnsw, so part of the speed is bought with result quality, and hnsw_rs is run without its parallel insert.

**Why tier C:** First-party; the comparison bench (benches/compare.rs) and pinned competitor versions are public, but no CPU, OS or rustc version is given.

## Use it when

- Single-threaded index builds and queries on small to medium sets (up to tens of thousands of vectors) where QPS matters more than the last points of recall
- You want a lock-free read path and are willing to enable PruneStrategy::Heuristic when recall drops

## Skip it when

- High-dimensional sets of 10k vectors and up where recall matters: 78.0% recall@10 at 50k x 128 against 93.2% for rust-cv's hnsw
- Concurrent inserts from many threads, which were not compared

## How it is fast

The default PruneStrategy::Simple keeps a node's M nearest neighbours by sort-and-truncate over stored distances instead of running the full diversity heuristic, the graph is read without locks, and inserts do not clone per-item heap data. hnsw_rs takes a parking_lot RwLock on every layer access and rust-cv's hnsw applies the full heuristic to every reverse-edge prune.

## What it costs

- The fast default prune gives up recall at larger n and dimension; the Heuristic prune recovers only about 1 point
- 4 extra bytes per edge for the stored neighbour distance

## Problems with the evidence

- No hardware, OS or toolchain given, and no benchmark date
- hnsw_rs was run single-threaded with inserts serialised, though it is designed for parallel insert
- Speed is compared at a fixed ef rather than at equal recall; the recall-vs-QPS curves are only in images
- The section heading names hnsw_rs v0.3.4 and the setup line v0.3.3
- Synthetic vectors only, no standard ANN dataset (SIFT, GloVe)
- The repository is at version 2.0.0 while crates.io's latest release is 1.0.1

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> ## Benchmark — ours vs. `hnsw_rs v0.3.4` and `hnsw v0.11` (rust-cv)
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> > **Setup:** M = 16 · ef\_construction = 200 · K = 10 · 500 queries · metric = L2(f32)
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> > Single-threaded · release build · ground truth = brute-force exact L2.
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> > - **hnsw\_rs v0.3.3** — Jean-Pierre Both (Rayon + `parking_lot::RwLock`, inserts serialised)
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> | n=50k, dim=128 | 2 241 | 1 045 | **▲2.14×** | 733 | **▲3.06×** |
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> | n=10k, dim=32 | 7 999 | 2 990 | **▲2.68×** | 2 588 | **▲3.09×** |
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> | n=50k, dim=128 | 1 836 | 864 | **▲2.12×** | 491 | **▲3.74×** |
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> | n=10k, dim=128 | 95.6% | 93.6% | +2.0 pp | 98.7% | **−3.1 pp** |
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> | n=50k, dim=128 | 78.0% | 75.2% | +2.8 pp | 93.2% | **−15.2 pp** |
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> **1.5–3.7× faster** than hnsw\_rs and **1.5–3.9× faster** than hnsw v0.11 across all workloads and ef values.
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/README.md)

> hnsw_rs = "0.3.4"
>
> — [github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6e…](https://github.com/nataliyakosmyna/fast-hnsw/blob/c682e6a955b770f6c95ec9f6ebb258e62aec6ded/Cargo.toml)

</details>
