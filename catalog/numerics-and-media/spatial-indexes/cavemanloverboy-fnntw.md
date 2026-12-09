# FNNTW (Fastest Nearest Neighbor in the West)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Parallel-build kd-tree for kNN that beat 2022 kiddo 34 ms to 110 ms on its benchmark; kiddo v5 now answers queries faster.

| | |
|---|---|
| **Beats** | kiddo (2022 release), nabo-rs, SciPy cKDTree and pykdtree |
| **Claimed result** | 100,000-point build + 1,000,000 1-NN queries, AMD EPYC 7502P, 48 threads: FNNTW 12 ms build, 22 ms query, 34 ms total vs kiddo 26 / 84 / 110 ms, nabo-rs 25 / 30 / 55 ms, SciPy cKDTree 31 / 38 / 69 ms, pykdtree 12 / 35 / 47 ms. Later third-party run (Ryzen 5900X): 1-NN per 1,000 queries FNNTW 80817 ns vs Kiddo v5 immutable 49797 ns; nearest 100 FNNTW 1473580 ns vs Kiddo v5 550944 ns. |
| **Workload** | Building a kd-tree over 100,000 uniform random 3D points and querying 1,000,000 uniform points for the nearest neighbour |
| **Metric** | Build and query time (ms) |
| **Hardware** | AMD EPYC 7502P, 48 threads |
| **Toolchain** | stable; release profile with fat LTO and codegen-units = 1 |
| **Measured** | 2022-08 |
| **Last commit** | 2024-01-23 |
| **Platforms** | Any (Rust, with a Python binding pyfnntw) |
| **Install** | cargo add fnntw |
| **Links** | [repository](https://github.com/cavemanloverboy/fnntw) · [documentation](https://docs.rs/fnntw) · [benchmark](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md) |

## Verdict

FNNTW's own table (100,000-point build plus 1,000,000 1-NN queries on a 48-thread EPYC 7502P) put it at 34 ms against 110 ms for the kiddo of August 2022 and 55 ms for nabo-rs. Kiddo has since been rewritten: in the kiddo author's later comparison, which includes FNNTW 0.2.3, kiddo v5's immutable tree answers 1-NN queries in 49,797 ns per 1,000 queries against 80,817 ns for FNNTW and nearest-100 in 550,944 ns against 1,473,580 ns, so FNNTW no longer leads on queries. Its build time is close to nabo's, and the crate has had no release since April 2023.

**Why tier C:** First-party table with the CPU and thread count stated but no published harness for the other libraries; the counter-evidence is from kiddo's author, a competitor, with public benchmark code.

## Use it when

- Build-heavy workloads that construct many trees of ~1e5 points (cosmology summary statistics)
- Periodic boundary conditions, which it supports directly

## Skip it when

- Query-heavy workloads: current kiddo v5 immutable trees answer 1-NN and kNN queries faster
- You need an actively maintained crate

## How it is fast

Splits with select_nth_unstable (and a parallel approximate median for large trees) so partitioning comes free, builds subtrees in parallel with rayon, uses unchecked indexing with compile-time dimensions, and suggests tcmalloc.

## What it costs

- Liberal unsafe indexing
- Best results rely on tcmalloc, not supported everywhere

## Problems with the evidence

- The README's kiddo figure is for kiddo's 2022 release, before its v2-v5 rewrites
- Python libraries were timed against a 48-thread Rust run; thread settings for each are not stated
- The independent comparison is by the author of kiddo

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Over 100 realizations of the datasets and query points, the following results are obtained for the average build (serial) and 1NN query times on an AMD EPYC 7502P using 48 threads.
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> | FNNTW | 12 | 22 | 34 |
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> | pykdtree (python)| 12 | 35 | 47  |
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> | nabo-rs (rust)| 25 | 30  | 55 |
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> | Scipy's cKDTree (python) | 31 | 38 | 69 |
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> | kiddo (rust)| 26 | 84 | 110 |
>
> — [github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8…](https://github.com/cavemanloverboy/fnntw/blob/c0d9d2cb0cb7a2bfaab90e5d63cd8edcc0e6814d/README.md)

> * [FNNTW](https://crates.io/crates/fnntw) v0.2.3
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> * Processor: Ryzen 5900X (12/24 core)
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> (full disclosure: I'm the author of Kiddo)
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> "id": "Query Nearest 1/Kiddo_v5_immutable_dynamic 3D f64/1000000", "mean": { "estimate": 49797.70079603059,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 1/FNNTW 3D f64/1000000", "mean": { "estimate": 80817.74136761941,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 100/Kiddo_v5_immutable_dynamic 3D f64/1000000", "mean": { "estimate": 550944.521085334,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 100/FNNTW 3D f64/1000000", "mean": { "estimate": 1473580.4840483528,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

</details>
