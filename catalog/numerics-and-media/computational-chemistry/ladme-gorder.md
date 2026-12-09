# gorder (lipid order parameters from Gromacs trajectories)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust tool for lipid order parameters from Gromacs runs; 2.5x faster than gmx order on one thread and 6.9x on eight for an atomistic membrane, 4x-120x faster than other scripts.

| | |
|---|---|
| **Beats** | gmx order, the order-parameter tool built into GROMACS (plus the field's scripts: calc_order, calc_op.tcl, LOOS order_params, buildH, g_lomepro, do-order, lipyphilic, order) |
| **Claimed result** | Atomistic POPC (both tails): gmx order 39.861 s vs gorder 1.5 15.772 s (1 thread) and 5.771 s (8 threads), about 2.5x and 6.9x (ratios derived from page data); one saturated chain: 20.7 seconds vs 10.6 seconds single-threaded. United-atom: gmx order 9.201 s vs 7.086 s (1 thread) and 1.759 s (8 threads). Coarse-grained Martini: order 19.473 s vs 4.579 s and 1.943 s |
| **Workload** | Lipid order parameters for 256 or 512 POPC lipids: atomistic CHARMM36 (64,500 atoms, 10,000 frames), coarse-grained Martini 3 (16,800 beads, 10,000 frames) and united-atom Berger (44,300 atoms, 3,000 frames), cold cache, whole analysis per command |
| **Metric** | wall time (hyperfine mean of 5 runs; 1 run for the slowest scripts) |
| **Hardware** | 8-core Intel Core i7-11700, Samsung 870 EVO SSD |
| **OS** | GNU/Linux Mint 20.2 |
| **Toolchain** | rustc 1.93.0 and gcc 9.4.0 for gorder 1.4-1.5; hyperfine with cold cache |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-04 |
| **Platforms** | Linux, macOS and Windows; command-line tool, Rust crate and Python package; MSRV 1.82 |
| **Install** | cargo install gorder |
| **Links** | [repository](https://github.com/Ladme/gorder) · [documentation](https://vachalab.github.io/gorder-manual/) · [benchmark](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/README.md) |

## Verdict

The repository's hyperfine logs back the README: on a 256-POPC atomistic membrane (10,000 frames) gmx order took 39.861 s against 15.772 s for gorder 1.5 on one thread and 5.771 s on eight, and the field's Python/Tcl scripts took 61 s to about 1,850 s. On the united-atom system, the case gmx order is designed for, the single-thread lead shrinks to 9.201 s vs 7.086 s, so most of the margin there comes from multithreading; the authors also report that gmx order computes wrong values for all-atom unsaturated tails.

**Why tier A:** First-party, but every timing is a committed hyperfine log next to the inputs and command (validation/), and the CPU, SSD, OS, rustc and gcc versions are stated; run counts are 5 for fast tools and 1 for the slow scripts.

## Use it when

- You compute lipid order parameters from long Gromacs trajectories, especially all-atom ones where gmx order gives wrong values for unsaturated carbons
- You want one tool for atomistic, united-atom and coarse-grained membranes with multithreading

## Skip it when

- A one-off united-atom analysis on a short trajectory, where gmx order is only slightly slower single-threaded
- Your simulation box is not orthogonal and you cannot spend the extra setup the manual describes

## How it is fast

Compiled Rust on the groan_rs trajectory library reads the xtc once and computes all bonds' order parameters in a single pass, split across threads, instead of gmx order's one run per chain or Python and Tcl loops over frames and atoms.

## What it costs

- Reading TPR files needs Gromacs 5.1 or newer; older systems need a PDB, GRO or PQR structure instead

## Problems with the evidence

- Authors' own benchmark on one machine; the comparison tools' times were recorded in March 2025 and gorder's for each release since
- The slow scripts (calc_order, calc_op.tcl, order_params, buildH, do-order, lipyphilic) were run once each
- Chart values for the other tools are in the PNG images; the text numbers are in the validation logs and performance/main_benchmarks.md

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were conducted using `gorder` version 1.5 on GNU/Linux Mint 20.2 with an 8-core Intel Core i7-11700 CPU and Samsung 870 EVO SSD. The benchmarks were run with a cold cache using [`hyperfine`](https://github.com/sharkdp/hyperfine).
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/README.md)

> Even if you only want to calculate lipid order parameters for a single (saturated) chain, `gmx order` is still much slower than `gorder` run using a single thread (20.7 seconds vs 10.6 seconds).
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/README.md)

> More importantly, note that `gmx order` does not calculate the order parameters correctly. **You should not use it for an atomistic system!**
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/README.md)

> Time (mean ± σ):     39.861 s ±  0.252 s
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/validation/aa_charmm/gmx_order/benchmark.dat)

> |       1.5        |    1    |   15.772 ± 0.025     |     97.2%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> |       1.5        |    8    |   5.771 ± 0.071      |     98.7%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> Time (mean ± σ):      9.201 s ±  0.161 s
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/validation/ua_berger/gmx_order/benchmark.dat)

> |       1.5        |    1    |   7.086 ± 0.024      |     97.2%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> |       1.5        |    8    |   1.759 ± 0.019      |     89.7%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> Time (mean ± σ):     19.473 s ±  0.227 s
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/validation/cg_martini/order/benchmark.dat)

> |       1.5        |    1    |   4.579 ± 0.034      |     96.5%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> |       1.5        |    8    |   1.943 ± 0.018      |     97.8%    |
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> - `gorder` v1.4–1.5: `rustc` 1.93.0, `gcc` 9.4.0
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> - **Atomistic (CHARMM36):** 256 POPC lipids, 64 500 atoms, 10 000 trajectory frames
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/performance/main_benchmarks.md)

> Time (abs ≡):        1854.721 s
>
> — [github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade36…](https://github.com/Ladme/gorder/blob/1beece37dc58a819be0a20b3ec691ef6cade365d/validation/aa_charmm/calc_order/benchmark.dat)

</details>
