# hungarian (Kuhn-Munkres assignment solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Hungarian-algorithm assignment solver whose own README says the pathfinding crate is significantly faster (2x to 16.5x in its table) and recommends using that instead.

| | |
|---|---|
| **Beats** | pathfinding 2.0's kuhn_munkres_min, the Kuhn-Munkres implementation in the pathfinding crate |
| **Claimed result** | Average runtime, hungarian vs pathfinding: worst-case 5x5 2.42 us vs 1.19 us, 10x10 20.38 us vs 4.24 us, 25x25 546.88 us vs 59.66 us, 50x50 6.97 ms vs 422.05 us; generic 5x5 1.75 us vs 871.24 ns, 10x10 7.49 us vs 3.50 us, 25x25 86.33 us vs 33.91 us, 50x50 556.48 us vs 285.69 us, 100x100 3.97 ms vs 1.93 ms. pathfinding is 2.0x to 16.5x faster on the worst case and 1.9x to 2.5x on the generic case (derived from page data) |
| **Workload** | Minimum-cost assignment on square integer cost matrices: a worst case C(i, j) = (i + 1)(j + 1) from 5x5 to 50x50 and a generic case C(i, j) = i * width + j from 5x5 to 100x100 |
| **Metric** | time |
| **Hardware** | Intel Core i7-6700HQ (4 cores, 2.6 GHz), 16 GB RAM |
| **OS** | Ubuntu 16.04, Linux 4.8.0-53-generic x86_64 |
| **Toolchain** | Criterion 0.3 (rustc version not stated) |
| **Measured** | 2020-06-14 |
| **Last commit** | 2020-06-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add hungarian |
| **Links** | [repository](https://github.com/nwtnni/hungarian) · [documentation](https://docs.rs/hungarian/) · [benchmark](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md) |

## Verdict

The crate describes itself as fast, but its own README now tells users to switch: in the author's Criterion run pathfinding's kuhn_munkres was faster on every matrix, about 2x on the generic matrices up to 100x100 and from 2.0x to 16.5x on the worst-case matrices as they grow to 50x50 (derived from page data).

**Why tier C:** First-party Criterion benchmark in the repository with the CPU and OS stated, but no rustc version; it measures the crate against its competitor and the competitor wins.

## Skip it when

- Any new code: use pathfinding::kuhn_munkres, which its author recommends and which was faster on every size measured

## How it is fast

A direct O(n^3) Munkres (starring and covering) implementation over a flat row-major cost slice, using ndarray for the matrix and fixedbitset for covered rows and columns; version 1.1.0 reported a 2-4x gain over the crate's earlier code. The benchmark shows pathfinding's implementation doing the same job in less time on every size, increasingly so on the worst-case matrices.

## What it costs

- Takes a flat row-major slice, so no Matrix type to build; pathfinding needs its Weights trait or Matrix

## Problems with the evidence

- Measured against pathfinding 2.0 in 2020; pathfinding is now on 4.x and the table has not been rerun
- Only two synthetic, highly structured matrix families were measured

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **IMPORTANT**: The [`pathfinding`](https://github.com/samueltardieu/pathfinding) crate has a significantly faster [implementation](https://docs.rs/pathfinding/2.0/pathfinding/kuhn_munkres/index.html) of this algorithm (benchmarks below), uses traits to abstract over cost matrices, and is also better maintained. I recommend using it instead.
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> | Worst-Case  |     5 x   5 |                     2.42 us |                       1.19 us | | Worst-Case  |    10 x  10 |                    20.38 us |                       4.24 us | | Worst-Case  |    25 x  25 |                   546.88 us |                      59.66 us | | Worst-Case  |    50 x  50 |                     6.97 ms |                     422.05 us |
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> | Generic     |     5 x   5 |                     1.75 us |                     871.24 ns | | Generic     |    10 x  10 |                     7.49 us |                       3.50 us | | Generic     |    25 x  25 |                    86.33 us |                      33.91 us | | Generic     |    50 x  50 |                   556.48 us |                     285.69 us | | Generic     |   100 x 100 |   …
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> C(i, j) = (i + 1)(j + 1)  |  C(i, j) = (i * width) + j
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> Measured on a quad-core 2.6GHz Intel(R) i7-6700HQ with 16GB RAM; using Ubuntu 16.04 Linux x86\_64 4.8.0-53-generic
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> Greatly optimized performance (by a factor of 2-4 on benchmarks on matrices from 5x5 to 100x100)
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/README.md)

> use pathfinding::kuhn_munkres::kuhn_munkres_min;
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/benches/benchmark.rs)

> pathfinding = "2.0"
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/Cargo.toml)

> criterion = "0.3"
>
> — [github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e…](https://github.com/nwtnni/hungarian/blob/37f74bcd20d5a5c13a625b75aec2e2ce9e03b0f4/Cargo.toml)

</details>
