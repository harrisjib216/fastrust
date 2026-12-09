# mgrs (Python MGRS conversion, Rust GEOTRANS backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> The mgrs Python package now converts MGRS coordinates with a Rust port of GEOTRANS, 1.4-2.1x faster than its previous C++ backend.

| | |
|---|---|
| **Beats** | The same package's optimized GEOTRANS 3.10 C++ backend through pybind11 |
| **Claimed result** | Per million conversions: scalar forward 0.5776 vs 0.4120 s (28.7%, 1.40x); scalar inverse 0.9528 vs 0.4995 s (1.91x); batch forward 0.2952 vs 0.1518 s (1.94x); batch inverse 0.8214 vs 0.3852 s (53.1%, 2.13x) |
| **Workload** | MGRS forward and inverse conversions of one million points at precision 5 through the Python API |
| **Metric** | Median seconds per million conversions (10 passes) |
| **Hardware** | macOS 26.5.2 ARM64 host |
| **OS** | macOS 26.5.2 |
| **Toolchain** | Rust 1.90.0, release profile with thin LTO and one codegen unit; AppleClang 21.0.0; CPython 3.12.15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python wheels (PyPI), Rust crate and TypeScript/WASM packages |
| **Install** | pip install mgrs |
| **Links** | [repository](https://github.com/hobuinc/mgrs) · [documentation](https://pypi.org/project/mgrs/) · [benchmark](https://github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e17/benchmarks/python-rust.rst) |

## Verdict

Medians of ten interleaved passes over one million points give 28.7% to 53.1% less time (1.40x-2.13x) for the Rust translation, with both builds sharing pybind11, compiler and no CPU-specific tuning, and all six million forward records matching C++. One macOS ARM64 host, single-threaded.

**Why tier A:** Pinned baseline commit, Rust and compiler versions, profile settings, seeded dataset hash and raw results are published; first-party.

## Use it when

- You convert large batches of coordinates to or from MGRS in Python

## Skip it when

- You need bit-for-bit identical inverse results to GEOTRANS C++: they match within tolerance, not exactly

## How it is fast

A native Rust translation of GEOTRANS 3.10 behind the unchanged pybind11 API, with batch entry points that avoid per-point overhead.

## What it costs

- The extension grew in size and still needs a C++17 compiler for pybind11

## Problems with the evidence

- One host and single-threaded
- Baseline is the same project's C++ backend, so this is Rust vs C++ rather than vs pure Python

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> On macOS 26.5.2 ARM64 with CPython 3.12.15, the Rust backend reduced elapsed time in all four public-API scenarios.
>
> — [github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e…](https://github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e17/benchmarks/python-rust.rst)

> * - Scalar forward      - 0.5776      - 0.4120      - 28.7%      - 1.40x    * - Scalar inverse      - 0.9528      - 0.4995      - 47.6%      - 1.91x    * - Batch forward      - 0.2952      - 0.1518      - 48.6%      - 1.94x    * - Batch inverse      - 0.8214      - 0.3852      - 53.1%      - 2.13x
>
> — [github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e…](https://github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e17/benchmarks/python-rust.rst)

> The Rust engine uses Rust 1.90.0 and the workspace release profile (thin LTO, one codegen unit).
>
> — [github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e…](https://github.com/hobuinc/mgrs/blob/833192562c90f1b1377bd4232fb1cc9139950e17/benchmarks/python-rust.rst)

</details>
