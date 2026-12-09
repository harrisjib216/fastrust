# XRD-Rust (Rust-accelerated pymatgen powder XRD calculator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with Python bindings (drop-in pymatgen class)` · `MIT` · 🟢 active

> Drop-in Rust replacement for pymatgen's powder XRD calculator: about 10.8x median serial speedup on 33k MC3D structures and 10.7x on 515k COD structures, up to 19.5x with 8 threads.

| | |
|---|---|
| **Beats** | pymatgen's XRDCalculator (pure Python/NumPy), the de facto powder XRD simulator in materials-informatics workflows |
| **Claimed result** | MC3D (33 142 structures): median serial SIMD speedup 10.8x (MAD 1.8x), 15.1x (MAD 3.8x) with 8 threads, maximum runtime reduction 40.5 s to 0.9 s. COD (515 181 structures): 10.7x (MAD 4.2x) serial, 19.5x (MAD 10.0x) with 8 threads, maximum 1437 min to 1 min. Paper v1: MC3D average speedup of 4.7 +- 1.6. README: MC3D 12.6× median |
| **Workload** | Simulate powder XRD patterns (2θ 2-60°, Mo radiation per the README) for every structure in MC3D (33,142) and COD (515,181), XRDCalculatorRust vs pymatgen XRDCalculator, serial with SIMD and with 8 Rayon threads. |
| **Metric** | time (per-structure speedup, median) |
| **Measured** | 2026-07 |
| **Last commit** | 2026-07-28 |
| **Platforms** | Linux, macOS, Windows (Python 3.10-3.13 wheels) |
| **Install** | pip install xrd-rust |
| **Links** | [repository](https://github.com/bracerino/xrd-rust) · [benchmark](https://arxiv.org/abs/2602.11709v3) |

## Verdict

XRD-Rust keeps pymatgen's structure handling and replaces the hot loops of XRDCalculator, producing the same patterns. In the paper's current version (v3), on 33,142 MC3D structures the median serial SIMD speedup is 10.8x (MAD 1.8x), and 15.1x with 8 threads. On 515,181 COD structures it is 10.7x serial and 19.5x with 8 threads, with a worst case cut from 1437 min to 1 min. The serial figure is a like-for-like single-thread comparison, so the claim holds. Note that v1 of the paper reported only a 4.7x average on MC3D before the SIMD work, and the README now quotes 12.6x for MC3D, so the exact figure depends on version and settings.

**Why tier C:** Written by the XRD-Rust authors and published in J. Appl. Cryst.; large public datasets and median/MAD statistics, but the abstract and README give no hardware or versions.

## Use it when

- High-throughput XRD pattern generation (ML training sets) with pymatgen structures
- Interactive diffraction tools where pymatgen's calculator is the bottleneck

## Skip it when

- Small one-off calculations where pymatgen's per-structure time is already negligible

## How it is fast

Reimplements the per-reflection structure-factor and intensity loops of pymatgen's XRDCalculator in compiled Rust with SIMD vectorisation, optionally parallelised across reflections with Rayon, while pymatgen still parses structures.

## What it costs

- Still depends on pymatgen for structure handling and symmetry

## Problems with the evidence

- First-party benchmark; hardware not stated in the abstract or README
- Reported figures changed across paper versions (4.7x average in v1, 10.8x median in v3) and the README (12.6x)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> For MC3D, XRD-Rust achieves a median serial SIMD speedup of 10.8x (median absolute deviation, MAD, 1.8x), increasing to 15.1x (MAD 3.8x) with 8-thread parallel execution, with a maximum runtime reduction from 40.5 s to 0.9 s.
>
> — [arxiv.org/abs/2602.11709v3](https://arxiv.org/abs/2602.11709v3)

> For COD, the median serial SIMD acceleration reaches 10.7x (MAD 4.2x), while 8-thread parallel execution yields 19.5x (MAD 10.0x), with a maximum reduction from 1437 min to 1 min.
>
> — [arxiv.org/abs/2602.11709v3](https://arxiv.org/abs/2602.11709v3)

> the Materials Cloud Three-Dimensional Structure Database (MC3D, 33 142 structures) and the Crystallography Open Database (COD, 515 181 structures)
>
> — [arxiv.org/abs/2602.11709v3](https://arxiv.org/abs/2602.11709v3)

> The method retains pymatgen for crystal structure handling while reimplementing the computationally intensive parts of the XRD calculation in Rust
>
> — [arxiv.org/abs/2602.11709v3](https://arxiv.org/abs/2602.11709v3)

> For the MC3D dataset, XRD-Rust achieves an average speedup of 4.7 +- 1.6
>
> — [arxiv.org/abs/2602.11709v1](https://arxiv.org/abs/2602.11709v1)

> - **MC3D** (33 142 structures): **⚡12.6×** median speedup (MAD 2.0×)
>
> — [github.com/bracerino/xrd-rust/blob/dbadf919cb1d8acbb74dd024889152cf…](https://github.com/bracerino/xrd-rust/blob/dbadf919cb1d8acbb74dd024889152cf1104ce49/README.md)

</details>
