# BM3DORNL (BM3D streak/ring-artifact removal for neutron tomography)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with Python bindings (PyO3)` · `MIT` · 🟢 active

> Rust BM3D ring-artifact remover for neutron tomography: 340x faster than the closed bm3d-streak-removal reference per sinogram, but 2.4x over TomoPy's stripe filters on the same Linux host.

| | |
|---|---|
| **Beats** | bm3d-streak-removal (the closed-source x86_64 reference implementation of Makinen et al.'s multiscale BM3D) and TomoPy's stripe-removal filters (wavelet-Fourier, sorting-fitting, sorting-based) |
| **Claimed result** | One 720x725 sinogram, Linux x86_64, mean of 100 runs: BM3DORNL streak mode 0.094 s vs bm3d-streak-removal 31.8 s (340x); Fourier-SVD 0.017 s (1900x); multiscale 0.389 s (82x); TomoPy methods 0.22-0.29 s, a 2.4x advantage for BM3DORNL on Linux and 17x on Apple Silicon (M2 Max: streak mode 0.20 s, TomoPy 3.5-3.6 s) |
| **Workload** | Ring/streak artifact removal on one synthetic 720x725-pixel neutron tomography sinogram with simulated ring artifacts, mean of 100 runs, comparing four BM3DORNL variants, three TomoPy stripe filters and bm3d-streak-removal. |
| **Metric** | time (s per sinogram) |
| **Hardware** | Linux x86_64 host with a 24-core AMD Threadripper; Apple M2 Max laptop (12 cores) for the Apple Silicon timings |
| **OS** | Linux, macOS |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux x86_64, macOS arm64, Windows (Python 3.12+ wheels) |
| **Install** | pip install bm3dornl |
| **Links** | [repository](https://github.com/ornlneutronimaging/bm3dornl) · [benchmark](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md) |

## Verdict

On one 720x725 sinogram (100 runs, 24-core Linux x86_64), BM3DORNL's default streak mode takes 0.094 s against 31.8 s for the bm3d-streak-removal reference (340x). Its lightweight Fourier-SVD mode takes 0.017 s (1900x). Its multiscale mode takes 0.389 s (82x) and reaches a higher SSIM than the reference (0.976 vs 0.967). Against the open-source default, TomoPy (0.22-0.29 s), the lead is a more modest 2.4x on the same Linux host. On an M2 Max laptop it grows to 17x, because TomoPy slowed to 3.5-3.6 s there. The large ratios compare a parallel Rust/Rayon implementation with a slow closed binary. The comparison is real but mixes parallelism and algorithm variants.

**Why tier A:** First-party (ORNL authors) JOSS paper with the benchmark study and scripts public on the repository's feature/joss-paper branch, the hosts described, and 100-run means; no independent reproduction.

## Use it when

- You remove ring/streak artifacts from tomography sinograms in Python and want BM3D-quality results interactively
- You need it on Apple Silicon or Python 3.11+, where bm3d-streak-removal is unavailable

## Skip it when

- TomoPy's filters already meet your quality needs on a many-core Linux box: the gap there was 2.4x, not 340x

## How it is fast

Rayon work-stealing parallelism across the sinogram, integral-image pre-screening and early termination in block matching, SIMD 8x8 patch distances, and FFT plans computed once and shared across threads; the Fourier-SVD mode replaces block matching with an FFT-guided low-rank filter.

## What it costs

- Uses all cores by default; per-core gains are not separated from parallelism

## Problems with the evidence

- The 340x and 1900x ratios are against a closed-source binary; against TomoPy on the same Linux host the gain is 2.4x
- One synthetic sinogram; the variants differ in quality (TomoPy SF had the highest SSIM, the reference the highest PSNR)
- First-party benchmark; tool versions are not listed in the paper

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Fourier-SVD is the fastest method at 0.017 seconds, achieving 1900$\times$ speedup over bm3d-streak-removal (31.8 seconds).
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> standard BM3DORNL processes sinograms in 0.094 seconds (340$\times$ faster than bm3d-streak-removal), while multiscale BM3DORNL takes 0.389 seconds (82$\times$ faster) due to pyramid processing.
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> TomoPy methods achieve processing times of 0.22--0.29 seconds.
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> Because the two hosts differ in core count, only same-machine ratios are comparable: BM3DORNL's speed advantage over the fastest TomoPy method grows from 2.4$\times$ on Linux x86_64 to 17$\times$ on Apple Silicon
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> on an Apple M2 Max laptop (12 cores) the TomoPy methods take 3.5--3.6 seconds per sinogram, 12--16$\times$ their times on the 24-core Linux x86_64 host, whereas BM3DORNL's streak mode takes 0.20 seconds
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> All BM3DORNL variants achieve SSIM scores of 0.943--0.976, with multiscale BM3DORNL reaching 0.976 -- above the reference bm3d-streak-removal implementation (0.967).
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44d…](https://github.com/ornlneutronimaging/bm3dornl/blob/e8d77f02b251191b0d6f44dcb716a52874455dd5/paper/paper.md)

> | bm3d-streak-removal (x86_64 only) | 31.8 s | not available |
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c827…](https://github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c8274c94b62bccd2e2b81/README.md)

> Linux x86_64, 24-core Threadripper
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c827…](https://github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c8274c94b62bccd2e2b81/README.md)

> Processing time for one 720×725 sinogram, mean of 100 runs (measured 2026-08-31 and 2026-09-02):
>
> — [github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c827…](https://github.com/ornlneutronimaging/bm3dornl/blob/4100e4d268f60b3be76c8274c94b62bccd2e2b81/README.md)

</details>
