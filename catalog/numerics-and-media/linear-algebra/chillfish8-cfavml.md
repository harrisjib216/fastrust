# CFAVML (SIMD vector math, against ndarray with OpenBLAS and SimSIMD)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> no_std SIMD vector math: ties OpenBLAS on dot, 2.4-3.7x ndarray on distances and sums, but SimSIMD wins on cosine.

| | |
|---|---|
| **Beats** | ndarray 0.15 with the OpenBLAS backend (single-threaded) on the same 1536-element vectors, plus the simsimd crate for distances |
| **Claimed result** | f32 x 1536 on Ryzen 7 PRO 8700GE: dot 54.82 ns vs ndarray 59.46 ns vs simsimd 65.63 ns; euclidean 51.86 vs 194.4 vs 69.42 ns; cosine 142.8 vs 347.7 vs 78.99 ns (simsimd faster); sum 35.92 vs 125.4 ns |
| **Workload** | Single-threaded dot product, cosine and squared Euclidean distance and horizontal sum over random 1536-element vectors (embedding size) |
| **Metric** | median time per call (Divan) |
| **Hardware** | Hetzner AX42, AMD Ryzen 7 PRO 8700GE (AVX-512) |
| **OS** | Linux |
| **Measured** | 2024-08-25 |
| **Last commit** | 2025-01-18 |
| **Platforms** | x86_64 (AVX2, AVX2+FMA, AVX-512 on nightly), aarch64 NEON, scalar fallback; no_std |
| **Install** | cargo add cfavml |
| **Links** | [repository](https://github.com/ChillFish8/cfavml) · [documentation](https://docs.rs/cfavml) · [benchmark](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/BENCHMARKS.md) |

## Verdict

On one core of a Ryzen 7 PRO 8700GE (v0.4.0 run, August 2024), with 1536-element f32 vectors, CFAVML's dot product took 54.82 ns vs 59.46 ns for ndarray's BLAS-backed dot (parity), while operations BLAS does not cover pulled ahead: squared Euclidean 51.86 ns vs 194.4 ns, cosine 142.8 ns vs 347.7 ns and sum 35.92 ns vs 125.4 ns, i.e. 2.4-3.7x (ratios derived from page data). Against the specialised SimSIMD library it is mixed: faster on dot and Euclidean (65.63 and 69.42 ns) but slower on cosine (78.99 ns). Float sums and distances are accumulated across SIMD lanes in a different order from a sequential loop, so results can differ in the last bits. The author calls the numbers a rough sanity check, and the repository has been quiet since January 2025.

**Why tier C:** First-party Divan runs with raw output committed and the CPU and BLAS setup described, but no rustc version, single runs, and the author warns they are rough.

## Use it when

- Distance and aggregate kernels over embedding-sized vectors, for example in a custom vector index
- no_std or allocation-free contexts that need SIMD math

## Skip it when

- Plain dot products where you already have BLAS
- Cosine similarity hot paths, where SimSIMD was faster

## How it is fast

Hand-written AVX2/FMA, AVX-512 and NEON kernels with runtime dispatch that keep several independent accumulators per lane and reduce horizontally only at the end.

## What it costs

- Slice-level API only; no matrices

## Problems with the evidence

- Float sums are reassociated, so results differ slightly from sequential addition
- Single runs; author calls them rough
- AVX-512 path needs nightly

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> This is a rough set of benchmarks of all the routines and their ballpark behaviour across various CPUs and architectures on a _single core_.
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/BENCHMARKS.md)

> Ran on a Hetzner AX42 (`AMD Ryzen™ 7 PRO 8700GE`)
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/BENCHMARKS.md)

> Ndarray compiled with openblas installed via `libopenblas-dev`.
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/BENCHMARKS.md)

> const DIMS: usize = 1536;
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benches/bench_distance_ops.rs)

> ├─ cosine                         │               │               │               │         │ │  ├─ cfavml                      │               │               │               │         │ │  │  ├─ f32        142.3 ns      │ 908.8 ns      │ 142.8 ns      │ 145.8 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> │  ├─ ndarray                     │               │               │               │         │ │  │  ├─ f32        343.5 ns      │ 364.8 ns      │ 347.7 ns      │ 348 ns        │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> │  ╰─ simsimd                     │               │               │               │         │ │     ├─ f32        74.47 ns      │ 100.8 ns      │ 78.99 ns      │ 79.13 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> ├─ dot_product                    │               │               │               │         │ │  ├─ cfavml                      │               │               │               │         │ │  │  ├─ f32        54.45 ns      │ 71.52 ns      │ 54.82 ns      │ 54.95 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> │  │  ├─ f32        58.18 ns      │ 77.82 ns      │ 59.46 ns      │ 59.6 ns       │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> │     ├─ f32        64.69 ns      │ 82.06 ns      │ 65.63 ns      │ 65.74 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

> ╰─ euclidean                      │               │               │               │         │    ├─ cfavml                      │               │               │               │         │    │  ├─ f32        50.67 ns      │ 70.4 ns       │ 51.86 ns      │ 52.02 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

>    │  ├─ f32        188.6 ns      │ 213.7 ns      │ 194.4 ns      │ 194.5 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

>       ├─ f32        68.32 ns      │ 85.67 ns      │ 69.42 ns      │ 69.58 ns      │ 2500    │ 12500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

>    │  ├─ f32   35.14 ns      │ 41.56 ns      │ 35.92 ns      │ 36.36 ns      │ 500     │ 2500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

>       ├─ f32   114.9 ns      │ 176.1 ns      │ 125.4 ns      │ 133.4 ns      │ 500     │ 2500000
>
> — [github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5…](https://github.com/ChillFish8/cfavml/blob/e08294788e7591c29de691589e6ad23c5dec7109/cfavml/benchmark-runs/hetzner-ax42-amd-cfavml-v0_4_0-2024-08-25.txt)

</details>
