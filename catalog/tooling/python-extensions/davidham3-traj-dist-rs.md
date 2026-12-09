# traj-dist-rs (trajectory distances in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings, rayon)` · `MIT` · 🟢 active

> Rust reimplementation of traj-dist's trajectory distances for Python; about 6.4x faster than traj-dist's Cython kernels on average, with the ~232x headline measured against its pure-Python fallback.

| | |
|---|---|
| **Beats** | traj-dist (bguillouet/traj-dist), in its Cython build and its pure-Python fallback |
| **Claimed result** | Average ~232x vs traj-dist (Python), ~6.4x vs traj-dist (Cython). Per pair vs Cython: 2.14x (SSPD spherical) to 12.46x (HAUSDORFF euclidean); vs Python up to 554.72x (DTW euclidean). Batch DTW, 1000-point trajectories: pdist 626.9434 ms (Cython) vs 62.1448 ms sequential / 10.3346 ms parallel (60.66x); 10-point pdist parallel 0.12x. |
| **Workload** | Single-pair distances (DTW, discrete Frechet, EDR, ERP, Hausdorff, LCSS, SSPD, EDwP) on short trajectories, Euclidean and spherical; batch pdist/cdist with DTW over 5 trajectories of 10, 100 and 1000 points |
| **Metric** | Median runtime per call (ms) |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; Rust crate |
| **Install** | pip install traj-dist-rs |
| **Links** | [repository](https://github.com/davidham3/traj-dist-rs) · [documentation](https://docs.rs/traj-dist-rs) · [benchmark](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md) |

## Verdict

traj-dist's normal installed path is its Cython kernels, and against those the speedup is 2.14-12.46x per pair (about 6.4x on average, 4x on spherical distances); the ~232x headline is against the pure-Python fallback. The 60.7x batch figure is parallel Rust against single-threaded Cython on 1,000-point trajectories, and at 10 points the parallel path is slower than Cython (0.12x for pdist). Single-pair timings use trajectories of 6-19 points, and no hardware is given.

**Why tier C:** First-party benchmark harness in the repository (scripts/benchmark) with a full median table, but no hardware, Python or rustc versions; measured with 1.0.0-rc.6.

## Use it when

- Computing distance matrices over many or long trajectories in Python
- Replacing traj-dist where its Cython build is hard to install

## Skip it when

- Small batches of short trajectories with the parallel path (slower than Cython at 10 points)
- You need traj-dist's exact continuous-Frechet, SSPD-spherical or EDR conventions without checking the documented differences, or its sowd_grid

## How it is fast

Each distance's dynamic program runs in compiled Rust over zero-copy NumPy arrays, and pdist/cdist loop over pairs natively and in parallel with rayon instead of calling a kernel per pair from Python.

## What it costs

- Binary wheel dependency
- API differs from traj-dist (required dist_type, DpResult return values)

## Problems with the evidence

- The 232x average is against pure-Python traj-dist, not the Cython build most installs use
- Batch 60.7x compares parallel Rust with single-threaded Cython
- Trajectories in the single-pair benchmark are 6-19 points; no hardware stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **Performance**: **~232x faster** than `traj-dist`'s Python implementation and **~6.4x faster** than Cython implementation on average
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/README.md)

> - **Batch Computation**: Native `pdist` and `cdist` functions with parallel support up to **~60.7x** faster than `traj-dist`
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/README.md)

> Against `traj-dist (Cython)`, the largest single-case speedup is **12.46x** on **HAUSDORFF (euclidean)**.
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> Against `traj-dist (Python)`, the largest single-case speedup is **554.72x** on **DTW (euclidean)**.
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> | SSPD            | spherical       | eps=None; g=None                   | 0.0357 ms      | 0.0764 ms            | 2.2901 ms            | 2.14x
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> | pdist      | euclidean       |          1000 |          10 | 626.9434 ms               | 62.1448 ms              | 10.3346 ms              | 10.09x          | 60.66x          |
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> | pdist      | euclidean       |            10 |          10 | 0.0832 ms                 | 0.0084 ms               | 0.6745 ms               | 9.90x           | 0.12x           |
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> roughly a factor of two at the 6-19 point trajectories timed > here.
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

> > **Provenance.** Measured with `traj-dist-rs 1.0.0-rc.6`.
>
> — [github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d0…](https://github.com/davidham3/traj-dist-rs/blob/42309b3efaf965cb36e655e3d0d02c9647ef26d1/mk_docs/docs/performance.md)

</details>
