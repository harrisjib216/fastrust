# PyXIRR (XIRR, XNPV and other financial functions, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `Unlicense` · 🟢 active

> Rust implementations of XIRR, XNPV and numpy-financial-style functions; XIRR runs 45-66x faster than a SciPy Newton solver and 163-178x faster than pure Python.

| | |
|---|---|
| **Beats** | The xirr package's approach (a Python XNPV solved with scipy.optimize.newton) and a pure-Python XIRR from Stack Overflow |
| **Claimed result** | ns per XIRR call on 100 cash flows: pyxirr 5841.05, SciPy-based 385499.5, pure Python 954203.5; on 1000 cash flows: pyxirr 56698.71, SciPy-based 2564157.1, pure Python 10084645.1. 66x and 163x at 100, 45x and 178x at 1000 (ratios derived from page data) |
| **Workload** | cargo bench calling each implementation through PyO3 on the same random cash-flow series of 50, 100, 500 and 1,000 payments. |
| **Metric** | latency |
| **Hardware** | GitHub Actions ubuntu-latest runner |
| **OS** | Ubuntu (GitHub-hosted runner) |
| **Toolchain** | Python 3.11, Rust nightly, scipy 1.x |
| **Measured** | 2025-07-13 |
| **Last commit** | 2025-11-03 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install pyxirr |
| **Links** | [repository](https://github.com/Anexen/pyxirr) · [documentation](https://anexen.github.io/pyxirr/) · [benchmark](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js) |

## Verdict

The continuous benchmark's latest run (July 2025) shows PyXIRR computing XIRR over 100 cash flows in 5.8 us against 385 us for the SciPy-based version (66x) and 954 us for the pure-Python one (163x); at 1,000 cash flows the gaps are 45x and 178x. 'Much faster than the other implementations' holds by one to two orders of magnitude.

**Why tier C:** First-party; the benchmark code and the workflow (Python 3.11, nightly Rust, GitHub-hosted ubuntu-latest runner) are public and every run's raw data is committed, but no CPU is stated.

## Use it when

- You compute XIRR or XNPV for many portfolios or cash-flow series
- You want numpy-financial functions (PMT, IRR, NPV) with a faster implementation

## Skip it when

- You compute a handful of IRRs where milliseconds do not matter

## How it is fast

The root finder and the XNPV sums run as compiled loops over the cash flows in one native call; the SciPy version calls a Python lambda that rebuilds the sum with Python arithmetic and date subtraction on every Newton iteration.

## What it costs

- A compiled dependency

## Problems with the evidence

- First-party CI benchmark; the latest committed run is from July 2025
- The pure-Python baseline is a simple step-halving search, not a library

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> PyXIRR is much faster than the other implementations.
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/README.md)

> Rust implementation has been tested against existing [xirr](https://pypi.org/project/xirr/) package (uses [scipy.optimize](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.newton.html) under the hood)
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/README.md)

> "timestamp": "2025-07-13T09:48:32Z",
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_python_100",             "value": 954203.5,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_python_1000",             "value": 10084645.1,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_rust_100",             "value": 5841.05,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_rust_1000",             "value": 56698.71,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_scipy_100",             "value": 385499.5,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> "name": "bench_scipy_1000",             "value": 2564157.1,
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/docs/bench/data.js)

> return scipy.optimize.newton(lambda r: xnpv(r, values, dates), 0.0)
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/benches/comparison.rs)

> bench_rust!(bench_rust_100, "tests/samples/rw-100.csv");
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/benches/comparison.rs)

> python-version: 3.11
>
> — [github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68…](https://github.com/Anexen/pyxirr/blob/5f31a85684051fb6badb542afba0ac1af5a68f9c/.github/workflows/bench.yaml)

</details>
