# phlite (Rust persistent homology for Python, against ripser, giotto-ph and GUDHI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust persistent-homology library for Python that beat ripser.py on every dense Rips case (up to 7x) and giotto-ph by 1-2.2x on one thread, though GUDHI wins on huge planar alpha complexes.

| | |
|---|---|
| **Beats** | ripser.py 0.6.15 (the usual Vietoris–Rips persistence package in Python) and giotto-ph 0.2.4 (ripser with parallelism); GUDHI 3.13.0 for alpha, flag, weighted Rips and extended persistence |
| **Claimed result** | One thread, i7-1185G7: Rips n=400 dim≤2 ripser 3.64 s, giotto-ph 1.01 s, phlite 518.0 ms; Rips n=1000 dim≤2 giotto-ph 18.42 s vs phlite 8.54 s (ripser out of memory); noisy sphere n=400 7.65 s vs 6.91 s but 546 MB vs 7 MB. GUDHI: flag complex weights n=1000 338.33 s vs 48.43 s; shortest-path flag n=300 4.05 s vs 228.2 ms; alpha n=1000000 in the plane 23.21 s vs 167.22 s (7.20× slower). README: 1–2.2× faster than giotto-ph and 1.4–7× faster than ripser |
| **Workload** | Vietoris–Rips persistence of random and noisy-manifold point clouds (100 to 2,000 points, dimension up to 2) from distance matrices; alpha, flag, weighted-Rips, extended-persistence, cubical and explicit-complex cases against GUDHI, flagser, grpphati, Cubical Ripser and PHAT |
| **Metric** | wall time, fastest of several runs (one for the largest cases), plus peak heap memory from memray; one thread unless labelled parallel |
| **Hardware** | Intel Core i7-1185G7 @ 3.00GHz (8 threads) |
| **OS** | Linux x86_64 |
| **Toolchain** | Python 3.11.13; ripser 0.6.15, giotto-ph 0.2.4, GUDHI 3.13.0 (from the lock file); phlite at commit 8a41862 |
| **Measured** | 2026-11-16 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Python 3.10+ wheels (PyPI) and Rust crates |
| **Install** | pip install phlite |
| **Links** | [repository](https://github.com/tomchaplin/phlite) · [documentation](https://phlite.tomchaplin.xyz/book/) · [benchmark](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md) |

## Verdict

Every barcode is checked against the reference package, and on one thread phlite's default beat ripser.py on every dense Rips case run (n=400 points, dimension 2: 518.0 ms vs 3.64 s) and giotto-ph's single-thread mode by 1.0-2.2x. Against GUDHI it was 2-10x faster on flag complexes and extended persistence. The README lists its losses as plainly: GUDHI's alpha complex is 7.2x faster on a million planar points, Cubical Ripser wins on 3D volumes, and on long-bar point clouds phlite's default Rips used 546 MB where giotto-ph used 7 MB.

**Why tier A:** First-party, but the pytest-benchmark harness, raw JSON results, CPU, Python version, commit and date are published, baseline versions are pinned in the lock file, and each benchmark checks barcodes agree with the reference.

## Use it when

- You compute Vietoris–Rips barcodes in Python with ripser.py or giotto-ph and want them faster on one or several threads
- You need flag complexes, path homology or extended persistence where GUDHI or grpphati are slow

## Skip it when

- Memory is tight and your point clouds have long bars (the default column storage used 546 MB against giotto-ph's 7 MB on one sphere)
- Alpha complexes of around a million planar points, or 3D cubical volumes, where GUDHI or Cubical Ripser are faster

## How it is fast

Ripser's tricks (cohomology with clearing, apparent pairs, implicit coboundaries recomputed on demand instead of stored) are factored into generic Rust oracles, so the same reduction serves Rips, flag, path-homology and cubical complexes; column-storage choices ('merged', 'heap', 'uncached') trade memory for speed, and a lock-free parallel reduction in the style of giotto-ph uses several threads.

## What it costs

- Several column-storage configurations to choose between; the fastest one per case is not always the default
- A compiled extension; giotto-ph has no wheels for Python after 3.12, which is a point in phlite's favour

## Problems with the evidence

- One laptop CPU and a few families of synthetic inputs; the README calls the results indicative
- Run at a commit with uncommitted changes (8a41862), as the report states
- Default Rips storage can use far more memory than giotto-ph on inputs with long bars; other configurations narrow this

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> * Vietoris–Rips: 1–2.2× faster than giotto-ph and 1.4–7× faster than ripser;
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/README.md)

> * GUDHI's alpha and Delaunay–Čech complexes are 7–8× faster on a million points in the plane (phlite is level or   up to 2.4× faster up to 100,000 points, and in space); * on point clouds with long bars, Rips' default uses far more memory than giotto-ph (546 MB against 7 MB on a noisy   sphere of 400 points; other column choices narrow this), and flagser uses 2–4× less memory than phlite.
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/README.md)

> * Machine: 11th Gen Intel(R) Core(TM) i7-1185G7 @ 3.00GHz (8 cores), Linux x86_64 * Measured 2026-11-16 at commit `8a41862 (with uncommitted changes)`
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | rips n=400 dim≤2 | 3.64 s · 11 MB | 1.01 s · 4 MB | 430.0 ms · 4 MB | 518.0 ms · 4 MB | 189.9 ms · 5 MB | 927.9 ms · 6 MB |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | rips sphere n=400 dim≤2 | 18.36 s · 14 MB | 7.65 s · 7 MB | 6.81 s · 8 MB | 6.91 s · 546 MB | 6.36 s · 6 MB | 7.54 s · 546 MB |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | rips n=1000 dim≤2 | giotto-ph (1 thread): 18.42 s · 19 MB | 8.54 s · 24 MB (0.46×) |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | weight n=1000 p=0.1 dim≤2 | gudhi: 338.33 s · 452 MB | 48.43 s · 655 MB (0.14×) |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | shortest path n=300 p=0.02 dim≤1 | gudhi: 4.05 s · 1694 MB | 228.2 ms · 7 MB (0.06×) |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> | alpha plane n=1000000 | gudhi: 23.21 s · 10 MB | 167.22 s · 26 MB (7.20×) |
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

> Python 3.11.13.
>
> — [github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b3…](https://github.com/tomchaplin/phlite/blob/40151667808ea69226b3eb1d026d1a3b31e6bdf4/python-tests/BENCHMARKS.md)

</details>
