# OxiBLAS

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust BLAS/LAPACK that runs GEMM at 92-120% of OpenBLAS on one Apple M3 core; its bigger multi-thread wins come from OpenBLAS scaling poorly onto efficiency cores.

| | |
|---|---|
| **Beats** | OpenBLAS 0.3.30 (Homebrew build, neoversen1 kernels, OpenMP) |
| **Claimed result** | Apple M3, OxiBLAS speed as % of OpenBLAS: single-thread f64 GEMM 92-99% (n=1024: 55.0 vs 56.8 GFLOPS), f32 101-120%; 4 threads within 5%; 8 threads 115-169%, e.g. f64 n=512 228.1 vs 134.7 GFLOPS (169%) and n=2048 223.9 vs 195.2 (115%); GEMV 100×100 550 ns vs 1.22 µs (222%) but 97% at 5000×5000 |
| **Workload** | Dense BLAS routines (GEMM at n = 64 to 2048, GEMV, DOT, AXPY, TRSM, SYRK) on shared Mat buffers |
| **Metric** | GFLOPS or time per call; ratio is OxiBLAS speed as a percentage of OpenBLAS's |
| **Hardware** | Apple M3 MacBook Pro (4 performance + 4 efficiency cores) |
| **OS** | macOS 27.2 |
| **Toolchain** | rustc 1.95.0 |
| **Measured** | 2026-11-09 |
| **Last commit** | 2026-11-18 |
| **Platforms** | x86_64 (SSE4.2, AVX2/FMA, AVX-512F) and AArch64 (NEON; opt-in SME2) |
| **Install** | cargo add oxiblas |
| **Links** | [repository](https://github.com/cool-japan/oxiblas) · [documentation](https://docs.rs/oxiblas) · [benchmark](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md) |

## Verdict

On one thread f64 GEMM reaches 92-99% of OpenBLAS and f32 101-120%, and on 4 threads the two are within 5%. The large 8-thread wins (115-169%) come from OpenBLAS getting slower when the M3's efficiency cores join, so they are a hybrid-core effect. Earlier published figures were withdrawn as 8x too high, and x86_64 has no current comparison.

**Why tier A:** Comparison benchmark in the repository, Criterion medians over several runs, CPU, OS, rustc 1.95.0 and OpenBLAS build stated; first-party, one machine.

## Use it when

- You want BLAS-level GEMM in Rust without linking a C/Fortran BLAS
- You run multi-threaded BLAS on Apple silicon, where OxiBLAS used the efficiency cores better than OpenBLAS

## Skip it when

- You run on x86_64: the README has no current OpenBLAS comparison there, and the DOT, NRM2 and GEMV kernels behind the wins are NEON-only
- Single-thread f64 GEMM is your bottleneck: OpenBLAS was 1% to 9% faster

## How it is fast

BLIS-style blocked algorithms with architecture-specific SIMD micro-kernels and cache-aware blocking; SYRK computes only the referenced triangle's tiles, and TRSM packs diagonal blocks with their reciprocals and updates the rest with in-place GEMMs.

## What it costs

- gemm() stays sequential; parallel GEMM needs the parallel feature and an explicit Par::Rayon argument

## Problems with the evidence

- Figures published before 0.2.3 were withdrawn: their GFLOPS were 8 times too high and the 'OpenBLAS' column measured OxiBLAS's own cblas layer
- The M3 figures predate 0.2.4 and were not re-measured
- OpenBLAS's speed at small sizes changed between processes, and the 8-thread figures varied by up to 19% between runs

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Measured on 2026-11-09 on an Apple M3 (MacBook Pro) with 4 performance and 4 efficiency cores, macOS 27.2, using rustc 1.95.0 and Homebrew OpenBLAS 0.3.30 (`neoversen1` kernels, OpenMP). The `comparison` benchmark reproduces the OpenBLAS tables.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> Ratio is OxiBLAS's speed as a percentage of OpenBLAS's, so above 100% means OxiBLAS is faster.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> Disregard figures published before 0.2.3. Their GFLOPS were 8 times too high, and their OpenBLAS columns measured OxiBLAS's own `cblas_*` layer. See the CHANGELOG.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> The figures below predate 0.2.4 (the Apple M3 ones were measured on 0.2.3) and were not measured again for 0.2.4. The GEMM changes of 0.2.4 and their measured effect on small and thin products are in the CHANGELOG.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | 64 | 45.0 | 49.1 | 92% | 103.0 | 85.8 | 120% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | 1024 | 55.0 | 56.8 | 97% | 116.8 | 115.8 | 101% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> f64 GEMM runs at 92-99% of OpenBLAS and f32 GEMM at 101-120%.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | 512 | 8 | 228.1 | 134.7 | 169% | 436.3 | 326.2 | 134% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | 2048 | 8 | 223.9 | 195.2 | 115% | 474.1 | 387.8 | 122% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> On 4 threads the two libraries are within 5% of each other. OxiBLAS gains 30-40% from the efficiency cores, while OpenBLAS is 8-15% slower on 8 threads than on 4 at n = 512 and 1024
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> The 8-thread figures varied by up to 19% between runs
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | GEMV | 100×100 | 550 ns | 1.22 µs | 222% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> | GEMV | 5000×5000 | 3.64 ms | 3.53 ms | 97% |
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> The DOT, NRM2 and GEMV kernels behind these rows are aarch64 (NEON) only; x86_64 keeps the older kernels.
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> Not re-measured since 0.1.0: 2025-12-27, OxiBLAS only, on an Intel Xeon E5-2623 v4
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

> `gemm()` itself stays sequential, with or without the feature. Pass `Par::Rayon` to use Rayon's thread pool:
>
> — [github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b5…](https://github.com/cool-japan/oxiblas/blob/77981b029643667b77a23e87735795b523703556/README.md)

</details>
