# fast-umap (GPU parametric UMAP, against umap-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> GPU parametric UMAP whose '4.7x faster than umap-rs' pits 50 GPU epochs against 200 CPU epochs plus a naive k-NN written into the benchmark.

| | |
|---|---|
| **Beats** | umap-rs 0.4.5 (classical CPU UMAP) fed by a k-NN graph that the benchmark computes itself |
| **Claimed result** | Total time, fast-umap vs umap-rs: 500 × 50 0.84s vs 0.08s; 5 000 × 100 6.75s vs 2.31s; 10 000 × 100 5.93s vs 8.68s (1.5×); 20 000 × 100 7.32s vs 34.10s (4.7×) |
| **Workload** | Random data of 500-20,000 samples by 50-100 features embedded to 2 dimensions with 15 neighbours; total time including data preparation, k-NN, fit and extraction |
| **Metric** | wall time |
| **Hardware** | Apple M3 Max |
| **OS** | macOS |
| **Last commit** | 2026-10-23 |
| **Platforms** | WGPU (Metal/Vulkan/DX12), MLX on Apple Silicon, or CPU through burn |
| **Install** | cargo add fast-umap |
| **Links** | [repository](https://github.com/eugenehp/fast-map) · [documentation](https://docs.rs/fast-umap) · [benchmark](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/README.md) |

## Verdict

The 'up to 4.7x faster than umap-rs' rows (7.32 s vs 34.10 s at 20,000 x 100) do not compare like with like. fast-umap trains for 50 epochs on the GPU while umap-rs runs 200, and the umap-rs total includes a k-NN step that the benchmark file writes itself: a single-threaded loop that computes every pairwise distance and fully sorts each row, O(n^2 log n), which umap-rs does not ship. That hand-written k-NN, not umap-rs, is what grows with n. On the author's own table umap-rs is faster up to 5,000 samples (0.08 s vs 0.84 s at 500 x 50), and no embedding-quality comparison is given for the fewer, parametric epochs.

**Why tier C:** First-party; the comparison program (examples/crate_comparison.rs) is public and the machine is named, but the baseline pipeline is the author's and there is no quality metric.

## Use it when

- You need a parametric UMAP that can transform new points, and have a GPU

## Skip it when

- Datasets under about 10,000 samples, where umap-rs was faster in the author's own table
- You need results matching classical UMAP embeddings

## How it is fast

Trains a small neural network on the GPU (burn/CubeCL) with a sparse edge-sampled UMAP loss, approximate NN-Descent k-NN for large inputs, and batched negative sampling.

## What it costs

- Parametric UMAP optimises a different objective than classical SGD UMAP

## Problems with the evidence

- Epoch counts differ (50 vs 200)
- The umap-rs side includes a single-threaded brute-force k-NN written in the benchmark
- No embedding-quality comparison

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **Up to 4.7× faster** than [umap-rs](https://crates.io/crates/umap-rs) on
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/README.md)

> Benchmarked on Apple M3 Max. Both crates receive identical random data. fast-umap runs 50 epochs (parametric, GPU); umap-rs runs 200 epochs (classical SGD, CPU). Total time includes data prep + KNN + fit + extract.
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/README.md)

> | 500 × 50 | 0.84s | 0.08s | 0.10× *(umap-rs faster)* |
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/README.md)

> | 5 000 × 100 | 6.75s | 2.31s | 0.34× *(umap-rs faster)* | | **10 000 × 100** | **5.93s** | **8.68s** | **1.5× faster** 🚀 | | **20 000 × 100** | **7.32s** | **34.10s** | **4.7× faster** 🚀 |
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/README.md)

> const FAST_UMAP_EPOCHS: usize = 50; const UMAP_RS_EPOCHS: usize = 200; // classical UMAP uses more epochs by convention
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/examples/crate_comparison.rs)

> // ─── Brute-force KNN (needed for umap-rs) ────────────────────────────────────
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/examples/crate_comparison.rs)

> distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/examples/crate_comparison.rs)

> let (knn_indices, knn_dists) = compute_knn(&data, sc.n_neighbors);
>
> — [github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e…](https://github.com/eugenehp/fast-map/blob/e5aa4f851e40d591d32f3818279ca935e5d93986/examples/crate_comparison.rs)

</details>
