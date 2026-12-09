# moyo (crystal symmetry finder in Rust; Python binding moyopy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust; bindings for Python, C, Fortran and JavaScript/WebAssembly` · `MIT OR Apache-2.0` · 🟢 active

> A Rust crystal symmetry finder from the Spglib organisation that is about 4x faster than Spglib in total over the Materials Project set, with 98% space-group agreement.

| | |
|---|---|
| **Beats** | Spglib (Python package, spglib 2.7.0 in the benchmark lockfile), the standard crystal symmetry library |
| **Claimed result** | 'moyopy is ~4x faster than spglib on average' (ratio of total time over the Materials Project set); 'Several times faster symmetry detection than Spglib' |
| **Workload** | Space-group detection for all Materials Project computed structure entries (matbench-discovery) at symprec 1e-4, 3e-4, 1e-3, 3e-3, 1e-2, 3e-2 and 1e-1 |
| **Metric** | sum of per-call wall time (perf_counter) across all structures and tolerances |
| **Toolchain** | Python; spglib 2.7.0 and moyopy (editable) per bench/uv.lock |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any cargo target; PyPI wheels (moyopy); npm (@spglib/moyo-wasm) |
| **Install** | pip install moyopy, or cargo add moyo |
| **Links** | [repository](https://github.com/spglib/moyo) · [documentation](https://spglib.github.io/moyo/python/) · [benchmark](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/analysis.ipynb) |

## Verdict

bench/mp/mp.py times spglib.get_symmetry_dataset against moyopy.MoyoDataset on every Materials Project structure from matbench-discovery at seven symprec values from 1e-4 to 1e-1, timing only the call with perf_counter. The notebook's summary is total spglib time over total moyopy time, stated as '~4x faster than spglib on average', and moyopy returns the same space group for 98% of structures. The committed scatter plot shows that this is an aggregate: spglib calls cluster from about 0.1 ms to 30 ms and moyopy from about 0.02 ms to 3 ms, with moyopy far ahead on the slow structures and a sizeable share of fast structures where moyopy takes longer than spglib (read from chart). The notebook outputs are stripped, so the 4x figure cannot be re-derived from the repo, and the machine is not stated.

**Why tier D:** First-party; public script and dataset, but the result is a scatter plot plus one sentence, with no hardware, versions at run time or numeric outputs.

## Use it when

- You run symmetry detection over large structure databases or in high-throughput workflows
- You want the same finder from Rust, Python, C, Fortran or the browser

## Skip it when

- You need Spglib's exact conventions, including its layer-group conventions, which moyo deliberately does not keep
- Your structures are small and simple, where per-call times are similar or Spglib is faster

## How it is fast

A fresh Rust implementation of symmetry search and standardization; its advantage is concentrated on the structures where Spglib is slowest.

## What it costs

- Different conventions and stricter input checks than Spglib in places

## Problems with the evidence

- Aggregate 4x; many individual structures are slower than with Spglib
- Machine not stated; numeric outputs not committed
- 2% of structures get a different space group at some tolerance

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Several times faster symmetry detection than Spglib for Materials Project dataset
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/README.md)

> moyopy is ~4x faster than spglib on average.
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/analysis.ipynb)

> df[\"time_spglib\"].sum() / df[\"time_moyopy\"].sum()
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/analysis.ipynb)

> moyopy gives the same group number for 98% of Materials Project structures.
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/analysis.ipynb)

> SYMPREC_LIST = [1e-4, 3e-4, 1e-3, 3e-3, 1e-2, 3e-2, 1e-1]
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/mp.py)

> start = perf_counter()                     spglib_dataset = get_symmetry_dataset(spglib_cell, symprec=symprec)                     time_spglib = perf_counter() - start
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/bench/mp/mp.py)

> moyo deliberately does **not** preserve its layer-group conventions
>
> — [github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8…](https://github.com/spglib/moyo/blob/546887c81e602730485b89fc207a6324e18e8d8c/docs/layer_architecture.md)

</details>
