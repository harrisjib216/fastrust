# fnloom (Rust-planned dataflow of Python functions, Hamilton-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> Rust planner and executor for Hamilton-style function dataflows that cuts framework overhead about 9-21x on repeat runs and handles graphs Hamilton cannot.

| | |
|---|---|
| **Beats** | Hamilton 1.90.0 (Apache Hamilton function-dataflow framework) |
| **Claimed result** | 1,000 nodes, layered: build 21.6 → 7.2 ms, repeat run 4.35 → 0.21 ms (21×); 1,000-input fan-in: repeat run 2.73 → 0.31 ms (9×); fan-out over 10,000 items: 24,767 → 4.97 ms (4,985×), build 0.28 → 0.47 ms; 10,000-node chain: Hamilton RecursionError |
| **Workload** | Building and running synthetic dataflow graphs of trivial Python node functions (layered, fan-in, chain, parameterized, fan-out) |
| **Metric** | Milliseconds per build and per repeat run |
| **Hardware** | Apple M2 Pro |
| **OS** | macOS |
| **Last commit** | 2026-11-17 |
| **Platforms** | CPython wheels on PyPI; no runtime Python dependencies |
| **Install** | pip install fnloom |
| **Links** | [repository](https://github.com/kelsayed17/fnloom) · [documentation](https://kelsayed17.github.io/fnloom/) · [benchmark](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md#performance) |

## Verdict

On graphs of trivial nodes, where framework overhead is all there is to measure, building a 1,000-node layered graph takes 7.2 ms against Hamilton's 21.6 ms and a repeat run 0.21 vs 4.35 ms (21x), partly because fnloom prepares a plan once while Hamilton re-plans on every call. The 4,985x fan-out figure is against Hamilton's experimental Parallelizable executor (24,767 ms for 10,000 items), and Hamilton fails outright with RecursionError on 10,000-node chains. The README is explicit that node functions still run at Python speed, so real pipelines whose nodes do work will see much smaller end-to-end gains; fan-out build is slower than Hamilton (0.47 vs 0.28 ms).

**Why tier C:** First-party; Apple M2 Pro and Hamilton's version are stated and the full benchmark tables are published, but not Python or Rust versions.

## Use it when

- Hamilton-style pipelines with many small nodes or run many times per process (e.g. per-request feature computation)
- Very deep or wide graphs that hit Hamilton's RecursionError

## Skip it when

- Node functions dominate runtime: they still run at Python speed
- You depend on Hamilton's plugin ecosystem or behaviours listed in fnloom's quirk register

## How it is fast

Graph construction, validation, ordering and dispatch happen in Rust, a request is compiled once with prepare() and re-run without re-planning, and execution is iterative rather than recursive.

## What it costs

- Deliberate behaviour differences from Hamilton (documented)

## Problems with the evidence

- Benchmarks use trivial nodes, so they measure framework overhead only
- Fan-out comparison is against Hamilton's experimental executor

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Milliseconds on an Apple M2 Pro, lower is better
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | 1,000 nodes, layered | 21.6 → **7.2** | 4.35 → **0.21** (21×) |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | 1,000-input fan-in | 3.02 → **1.47** | 2.73 → **0.31** (9×) |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | Fan-out over 10,000 items | 0.28 → 0.47 | 24,767 → **4.97** (4,985×) |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | 10,000-node chain | 207.5 → **63.4** | `RecursionError` → **1.34** |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | | Hamilton 1.90.0 | fnloom |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> Your node functions still run at Python speed. fnloom removes the overhead around them: planning, validation and dispatch.
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

> | Running a request again | Re-planned on every call | ✅ `prepare` once, `run` many times |
>
> — [github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1…](https://github.com/kelsayed17/fnloom/blob/34df9ada757960bfbe0c6b18dc4ea5fc1f8aed5f/README.md)

</details>
