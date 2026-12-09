# SciRS2 (SciPy-style scientific computing in pure Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Large pure-Rust SciPy-style library whose README speedup table (1.15x to 30x) never names what it was compared against.

| | |
|---|---|
| **Beats** | Unnamed in the README's table; the surrounding text implies NumPy/SciPy, while the 14.17x SIMD row is described elsewhere as faster than scalar operations |
| **Claimed result** | README table vs an unnamed baseline: element-wise 1M elements 0.71 ms vs 10.05 ms (14.17×), convolution 2.1 vs 52.5 ms (25.0×), bootstrap 8.9 vs 267.0 ms (30.0×), 1000×1000 matrix multiply 18.5 vs 23.2 ms (1.25×), 500×500 SVD 112.3 vs 128.7 ms (1.15×), 1M-point FFT 8.7 vs 11.5 ms (1.32×), K-means 321.5 vs 378.2 ms (1.18×). Related-project claims: 10-50x faster than pandas, up to 1.67x faster than PyTorch |
| **Workload** | Element-wise SIMD, convolution, statistics, bootstrap, Sobol, fractional FFT, matrix multiply, SVD, FFT, normal sampling and K-means on fixed sizes |
| **Metric** | Time (ms) and speedup ratio |
| **Hardware** | Apple M3 (ARM64), 24 GB RAM |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; optional CUDA, ROCm, Metal, WGPU and OpenCL backends |
| **Install** | cargo add scirs2 |
| **Links** | [repository](https://github.com/cool-japan/scirs) · [documentation](https://docs.rs/scirs2) · [benchmark](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md) |

## Verdict

The README's speedup table never names its baseline: its top row (14.17x element-wise on 1M elements) is described elsewhere in the same README as 'faster than scalar operations', not as faster than NumPy, so the table cannot support 'match or exceed NumPy/SciPy'. No raw output, script or date ties the table to the repository's SciPy comparison benches, and the related-project claims (10-50x faster than pandas, up to 1.67x faster than PyTorch) carry no data at all.

**Why tier D:** First-party summary table with an unnamed baseline and only a machine description; no linked results or method for these figures.

## Use it when

- You want SciPy-like APIs in pure Rust without Python or C dependencies

## Skip it when

- You are choosing it for speed over NumPy/SciPy: no published comparison names that baseline
- You need long-proven numerics: recent release notes describe replacing a simulated GPU mock with real dispatch and re-wiring orphaned modules, so parts of it are young

## How it is fast

SIMD kernels, work-stealing parallelism and cache-aware algorithms in a pure-Rust stack, with optional GPU backends.

## What it costs

- A very large surface area maintained by a small team

## Problems with the evidence

- The table's Baseline column is unnamed; the 14.17x row is described as versus scalar code
- No raw results, commands or dates accompany the table, although SciPy comparison benches exist in the repository

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Operation Category | Operation | SciRS2 | Baseline | Speedup | |-------------------|-----------|---------|-----------|---------| | **SIMD Operations** | Element-wise (1M elements) | 0.71 ms | 10.05 ms | **14.17×** | | **Signal Processing** | Convolution (bandwidth-saturated) | 2.1 ms | 52.5 ms | **25.0×** | | **Statistics** | Statistical Moments | 1.8 ms | 45.3 ms | **25.2×** | | **Monte Carlo**…
>
> — [github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f…](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md)

> - ⚡ Traditional operations match or exceed NumPy/SciPy performance - 🎯 Pure Rust implementation with no runtime overhead - 📊 Benchmarks run on Apple M3 (ARM64) with 24GB RAM
>
> — [github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f…](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md)

> - **Ultra-Optimized SIMD**: Advanced vectorization achieving up to 14.17x faster than scalar operations through cache-line aware processing, software pipelining, and TLB optimization
>
> — [github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f…](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md)

> - 10-50x faster than Python pandas for large datasets
>
> — [github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f…](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md)

> - Optimized inference (up to 1.67x faster than PyTorch) with quantization support
>
> — [github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f…](https://github.com/cool-japan/scirs/blob/d5c080e89fd0e277d80bf2d9e729eed05f08ee88/README.md)

</details>
