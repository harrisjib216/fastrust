# sofars (pure-Rust port of the IAU SOFA astronomy library, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT` · 🟢 active

> Pure-Rust IAU SOFA port: its 529x over pyerfa is a hoisted fixed-epoch case; sequential calls run at roughly ERFA speed.

| | |
|---|---|
| **Beats** | pyerfa 2.0.1.5 (NumPy ufuncs over ERFA, the C derivative of IAU SOFA used by Astropy) |
| **Claimed result** | atco13 fixed-epoch 529.28x (1649.688 ms vs 3.117 ms, hoisting); parallel on 2 cores about 1.8x-2.3x; sequential: atco13 var-epoch 1661.147 ms vs 1690.398 ms, atciq 1M 246.505 ms vs 297.094 ms, taitt 10M 173.657 ms vs 87.057 ms (slower) |
| **Workload** | Batch astrometry, time-scale, precession-nutation and ephemeris functions over 1,000 to 10 million NumPy rows, called from Python. |
| **Metric** | time (median wall clock) |
| **Hardware** | Linux x86_64 VM, 2 CPU cores |
| **OS** | Linux |
| **Toolchain** | Python 3.12, NumPy 2.5.5, pyerfa 2.0.1.5 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any (Rust crate); Python wheels |
| **Install** | cargo add sofars, or pip install sofars |
| **Links** | [repository](https://github.com/astro-xao/sofars) · [documentation](https://docs.rs/sofars) · [benchmark](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md) |

## Verdict

The README headline of 529.28x over pyerfa is atco13 with a fixed epoch, where sofars hoists the epoch-dependent ephemeris and matrix work out of the loop and evaluates it once for all 10,000 stars; pyerfa recomputes it per element. The other headline rows are the parallel build on two cores against single-threaded pyerfa. The project's own fuller table shows the sequential build at parity: atco13 with varying epochs 1661.147 ms vs 1690.398 ms, atciq at 1,000,000 rows 246.505 vs 297.094 ms, and taitt at 10 million rows slower (173.657 vs 87.057 ms). Per core, the Rust code is about as fast as ERFA's C; the gains are broadcasting and threads.

**Why tier C:** First-party; VM core count, Python, NumPy and pyerfa versions and the benchmark scripts are given, but not the CPU model.

## Use it when

- Transforming many star positions for one epoch and site, where hoisting turns O(N) ephemeris work into O(1)
- You want SOFA routines in Rust without a C toolchain

## Skip it when

- You expect per-element speedups over pyerfa/ERFA on one core: the sequential build is at parity or slower

## How it is fast

When the epoch or site is the same for every row, batch functions compute the ephemeris and rotation matrices once and broadcast them; large batches are split across a rayon pool. The per-element arithmetic is a straight port of SOFA and runs at about the speed of ERFA's C.

## What it costs

- Rayon's global pool can deadlock Python multiprocessing children started with fork

## Problems with the evidence

- Headline speedups mix two cores and algorithmic hoisting; pyerfa is single-threaded
- Two-core VM; the CPU model is not stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | `atco13 (fixed-epoch)` | 10,000 | 1649.688 ms | 3.117 ms | **529.28x** |
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/README.md)

> Measured on a Linux `x86_64` VM (`2` CPU cores, Python 3.12, `numpy 2.5.5`, `pyerfa 2.0.1.5`) using median wall time across warm-up and repeated runs.
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

> | 10,000 | `atco13 (var-epoch)` | 1690.398 ms | 1661.147 ms | 880.260 ms | **1.92x** / 1.89x |
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

> | 1,000,000 | `atciq` | 297.094 ms | 246.505 ms | 128.799 ms | **2.31x** / 1.91x |
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

> | 10,000,000 | `taitt` | 87.057 ms | 173.657 ms | 114.891 ms | 0.76x / **1.51x** |
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

> - **Hoisting gains**: Fixed-epoch/site broadcasting reduces `O(N)` ephemeris and matrix evaluation to `O(1)`, delivering **235.81x–529.28x** on `atco13` and **4.12x–4.48x** on `eqec06` over `pyerfa`.
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

> achieve ~**1.8x–2.3x** speedup on 2 cores
>
> — [github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c…](https://github.com/astro-xao/sofars/blob/f72b683208b4db08c0dc512a4ba793726c756a7c/bindings/python/README.md)

</details>
