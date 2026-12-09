# fast_hilbert (2D Hilbert curve mapping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> 2D Hilbert-curve encode/decode with a 512-byte lookup table that is about 3x faster than hilbert_curve on a full grid and up to 17x faster on small coordinates.

| | |
|---|---|
| **Beats** | The hilbert_2d 1.1, hilbert_curve 0.2 and hilbert crates (the other 2D Hilbert-curve crates on crates.io) |
| **Claimed result** | Full 256x256 grid to 1D: fast_hilbert 0.7 ms vs hilbert_curve 2.0 ms, hilbert_2d 2.5 ms, hilbert 32.1 ms ("more than twice as fast"). Single xy2h at order 64: 4 ns vs 67 ns (hilbert_curve), 73 ns (hilbert_2d), 690 ns (hilbert) for x=1, y=2; 32 ns vs 49 ns, 72 ns and 680 ns for x=u32::MAX-1, y=u32::MAX-2. About 2.9x faster than hilbert_curve on the full grid and 1.5x on the large coordinates (derived from page data). |
| **Workload** | Converting every point of a 256x256 discrete grid to its Hilbert index; single xy2h calls at order 64 with small and near-maximum coordinates |
| **Metric** | time |
| **Hardware** | Intel i5-6400 @ 2.70 GHz, 4 cores, 8 GB RAM |
| **Measured** | 2022-10 |
| **Last commit** | 2026-06-25 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add fast_hilbert |
| **Links** | [repository](https://github.com/becheran/fast-hilbert) · [documentation](https://docs.rs/fast_hilbert) · [benchmark](https://github.com/becheran/fast-hilbert/blob/e48bd241a603d927722dc5dab4a4f53c2c653634/README.md) |

## Verdict

Its tables support the claim: mapping the full 256x256 grid took 0.7 ms against 2.0 ms for hilbert_curve and 2.5 ms for hilbert_2d, and a single low-coordinate xy2h at order 64 took 4 ns against 67-73 ns. The figures are first-party and from 2021-2022 on an i5-6400.

**Why tier C:** First-party criterion figures with the competing crates in benches/benchmark.rs and the CPU stated, but no rustc version, OS or raw output, and from 2021-2022.

## Use it when

- Sorting points or tiles along a 2D Hilbert curve for locality (spatial indexes, cache-friendly layouts)
- Many encode/decode calls on small coordinates

## Skip it when

- You need more than two dimensions or Moore/Liu variants; hilbert or hilbert_2d cover those

## How it is fast

A 512-byte lookup table processes several bits of x and y per step with a state machine, and computation starts at the lowest order that covers the input rather than the full requested order, so small coordinates finish in a few table lookups.

## What it costs

- 2D only

## Problems with the evidence

- Figures are from 2021 (grid) and 2022 (per call) on one older desktop CPU
- No rustc version or raw criterion output in the README

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-08</summary>

> Benchmarking the conversion from full 256x256 discrete 2D space to the 1D hilbert space, shows that *fast_hilbert* more than **twice as fast** compared to the fastest 2D hilbert transformation libs written in rust. Benchmarked on a *Intel i5-6400 CPU @ 2.70 GHz, 4 Cores* with *8 GB RAM*:  | Library                                                | Time        | Description       |  ----------------…
>
> — [github.com/becheran/fast-hilbert/blob/e48bd241a603d927722dc5dab4a4f…](https://github.com/becheran/fast-hilbert/blob/e48bd241a603d927722dc5dab4a4f53c2c653634/README.md)

> For example the computation of `xy2h(1, 2, 64)` is very fast to compute using `fast_hilbert` compared to a higher x,y pair such as `xy2h(u32::MAX-1, u32::MAX-2, 64)`:  | Library          | x=1, y=2, order=64  | x=u32::MAX-1, y=u32::MAX-2, order=64    |  ----------------- | ------------------: | --------------------------------------: | | **fast_hilbert** |  **4 ns**           | **32 ns**          …
>
> — [github.com/becheran/fast-hilbert/blob/e48bd241a603d927722dc5dab4a4f…](https://github.com/becheran/fast-hilbert/blob/e48bd241a603d927722dc5dab4a4f53c2c653634/README.md)

</details>
