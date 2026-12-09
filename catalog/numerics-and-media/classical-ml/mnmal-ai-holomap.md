# holomap (deterministic UMAP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Seeded, bit-reproducible UMAP in pure Rust; its README times it at ~4.6 s against umap-learn's ~28 s on 1,000 points, with no published baseline harness.

| | |
|---|---|
| **Beats** | umap-learn (Python, Numba), the reference UMAP implementation |
| **Claimed result** | Wall-clock at 1k x 50-d points: ~4.6 s release-mode (holomap) vs umap-learn's ~28 s on the same machine; trustworthiness (k=15) blobs 0.954 vs 0.955 and swiss roll 0.991 vs 0.990. Version 0.3.0 made holomap ~1.35x slower than 0.2.0. |
| **Workload** | One fit_transform call with holomap's default parameters and seed 42 on 1,000 pseudo-random points in 50 dimensions; umap-learn run on the same data and parameters per the README. |
| **Metric** | wall-clock time for one embedding |
| **Toolchain** | release build; rust-toolchain tracks stable; umap-learn version not stated for the timing (fixtures use 0.5.12) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows and wasm32 (pure Rust, no BLAS or LAPACK); MSRV 1.93 |
| **Install** | cargo add holomap |
| **Links** | [repository](https://github.com/mnmal-ai/holomap) · [documentation](https://docs.rs/holomap) · [benchmark](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md) |

## Verdict

The README reports ~4.6 s for holomap against ~28 s for umap-learn on 1,000 points in 50 dimensions on the same machine (about 6x), with matching trustworthiness. Only the Rust side has a published harness (a single timed fit_transform on pseudo-random data); the umap-learn timing has no script, no machine and no indication of whether it includes Numba's first-call compilation, which at 1,000 points can be most of the run. The project itself says speed is not its point, and its exact O(N^2) kNN and serial SGD scale worse than umap-learn's approximate, parallel pipeline.

**Why tier C:** First-party, approximate figures; the holomap side is a public example, the umap-learn side is unpublished, and no hardware or versions for the timing are given.

## Use it when

- You need UMAP embeddings that are byte-identical run to run, for regression tests or reproducible research
- Small to medium datasets (the README's envelope is up to about 50,000 points) embedded from Rust or WASM without a Python runtime

## Skip it when

- Large datasets: exact kNN is O(N^2 d) and the SGD is single-threaded
- Throughput matters more than reproducibility: the project says its defining feature is not speed

## How it is fast

A compiled, allocation-light pipeline with no interpreter or JIT start-up: exact brute-force kNN with per-row quickselect, a merge-style fuzzy simplicial set over sorted CSR edges, Lanczos spectral initialization, and a single seeded serial SGD loop. Its speed advantage on small inputs comes from avoiding Python and Numba overhead rather than from a faster algorithm.

## What it costs

- Determinism costs speed: transcendentals go through the pure-Rust libm crate instead of glibc's vectorized versions, and there is a single serial random stream
- Exact kNN limits scale; past about 50,000 points you must supply your own kNN through fit_transform_with_knn

## Problems with the evidence

- No script or machine is published for the umap-learn timing, and it is not stated whether Numba compilation is included
- Approximate figures (~4.6 s, ~28 s) from a single dataset of 1,000 pseudo-random points
- The holomap figure has moved between releases (~3 s before 0.3.0, ~4.5 s on 0.3.0), and 0.3.0's switch to the libm crate cost ~1.35x throughput

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Measured (k=15 trustworthiness, same data, same params): blobs 0.954 vs umap-learn's 0.955; swiss roll 0.991 vs 0.990. Wall-clock at 1k×50-d points: ~4.6 s release-mode vs umap-learn's ~28 s on the same machine (was ~3 s before 0.3.0; ~4.5 s on 0.3.0
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> `holomap` does that for your data: UMAP-class dimensionality reduction whose defining feature is not speed — it's the contract.
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> And it costs throughput: ~1.35× slower on the shipped 1000×50-d bench, measured on the *non*-AVX2 host, so treat that as a lower bound.
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> The trade for exactness is scale: brute-force kNN is O(N²·d), so the honest ceiling is **≤ ~50k points**.
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> - Serial seeded SGD (single PCG64 stream — *all* pipeline randomness lives in one place)
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> | M1 | exact kNN + fuzzy simplicial set | stage intermediates match `umap-learn` 0.5.12 on fixtures | ✅ |
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/README.md)

> // 1k points, 50-d — deterministic pseudo-random data
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/examples/bench.rs)

> let emb = Holomap::builder(42).fit_transform(&data, d).unwrap();
>
> — [github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ec…](https://github.com/mnmal-ai/holomap/blob/b1815f54fdf0ba63ebeb1defabf0a870ecfb8dc3/examples/bench.rs)

</details>
