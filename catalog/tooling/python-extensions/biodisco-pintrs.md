# pintrs (pint-compatible physical units library with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> A drop-in pint replacement whose quantity arithmetic and conversions run in Rust, roughly 6-30x faster per scalar operation.

| | |
|---|---|
| **Beats** | pint 0.26.1 |
| **Claimed result** | Scalar: Quantity from string 0.46 us vs 66.86 us (146.3x), conversion km→m 0.28 vs 8.76 us (31.0x), multiply quantities 0.72 vs 6.02 us (8.4x), parse units 0.36 vs 2.14 us (6.0x); NumPy 1000 elements: sum 1.10 vs 20.82 us (19.0x), conversion 1.11 vs 9.40 us (8.5x), dBm→W 10.21 vs 23.12 us (2.3x) |
| **Workload** | 10,000 repetitions of scalar quantity operations and 1000-element NumPy quantity operations with warm unit caches |
| **Metric** | best of five timeit runs, microseconds per operation |
| **Hardware** | Intel Core i5-12600K |
| **OS** | Linux x86_64 |
| **Toolchain** | Python 3.13.5, pintrs 0.4.6 release build, NumPy 2.4.3 |
| **Measured** | 2026-09-15 |
| **Last commit** | 2026-09-15 |
| **Platforms** | CPython wheels; NumPy optional |
| **Install** | pip install pintrs |
| **Links** | [repository](https://github.com/BioDisCo/pintrs) · [documentation](https://pypi.org/project/pintrs/) · [benchmark](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md#how-much-faster) |

## Verdict

The published timeit script supports 6-31x on everyday scalar operations and 2.3-19x on 1000-element NumPy quantities. The largest figure, 146.3x for Quantity('9.81 m/s**2'), mostly reflects pintrs caching parsed unit expressions (up to 512) while pint re-tokenizes the whole expression on each call; parsing a unit string with both sides cached is 6.0x.

**Why tier A:** First-party, but the benchmark script is in the repository and the README states CPU, OS, Python, pint, NumPy and pintrs versions, the release build and the best-of-five method.

## Use it when

- Code doing many small unit-aware scalar operations in Python loops
- Unit-heavy pipelines where pint's per-operation overhead dominates

## Skip it when

- Work is on large arrays, where NumPy does the arithmetic either way
- You rely on pint features or behaviours pintrs has not reproduced

## How it is fast

Unit definitions, dimensional analysis and conversion factors live in a Rust registry with per-registry caches for parsed unit expressions and unit info; each operation is one native call instead of pint's Python-level UnitsContainer manipulation.

## What it costs

- Reimplementation: edge-case differences from pint are possible

## Problems with the evidence

- The 146.3x string-parsing figure benefits from pintrs' unit-expression cache under a repeated input
- Single machine, best-of-five timings

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured on 2026-09-15 on an Intel Core i5-12600K (Linux x86_64), with Python 3.13.5, pintrs 0.4.6 built in release mode, pint 0.26.1, and NumPy 2.4.3. Results are the best of five runs of 10,000 operations with warm unit caches;
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> | Quantity from string (`"9.81 m/s**2"`) | 0.46 us | 66.86 us | **146.3x** | | Conversion (km → m) | 0.28 us | 8.76 us | **31.0x** |
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> | Multiply quantities | 0.72 us | 6.02 us | **8.4x** | | Parse units (`"kg * m / s ** 2"`) | 0.36 us | 2.14 us | **6.0x** |
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> | Conversion (m → km) | 1.11 us | 9.40 us | **8.5x** | | Sum | 1.10 us | 20.82 us | **19.0x** |
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> | Logarithmic conversion (dBm → W) | 10.21 us | 23.12 us | **2.3x** |
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> **NumPy arrays (1000 float64 elements, created with `ureg.Quantity`):**
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/README.md)

> if let Some(cached) = self.unit_expr_cache.get(expr) {             return Ok(cached.clone());         }
>
> — [github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b…](https://github.com/BioDisCo/pintrs/blob/6e91920fddab7ed7ac6f8a71be7764b091b8ed12/src/registry.rs)

</details>
