# realtime_ndt_scan_matcher (TIER IV's Rust port of Autoware's NDT scan matcher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> ROS-free, no_std-capable Rust port of Autoware's NDT lidar scan matcher; 0.08x-0.77x the C++ kernel's worst-case align time and a 5x lower median on real on-map frames.

| | |
|---|---|
| **Beats** | Autoware's production C++ NDT scan-matcher align kernel (autoware_core 6541a276, FLANN kd-tree), built with GCC 11.4 at -O3 |
| **Claimed result** | Synthetic stress fixtures, 3,000 aligns each on an isolated core: Rust max / C++ max 0.08 to 0.77 (search-00: 588.1 ms vs 988.2 ms; subnormal: 8.2 ms vs 103.1 ms). İstanbul replay, 501 on-map frames: p50 20.9 ms vs 106.5 ms, max 57.2 ms vs 133.3 ms |
| **Workload** | The NDT align kernel only (no map loading, preprocessing or ROS scheduling) on ten constructed worst-case fixtures that both implementations process with matching work traces, plus an offline replay of 22,416 captured aligns from a 57-minute İstanbul drive, of which 501 do meaningful matching. |
| **Metric** | latency (p50, p99 and maximum per align) |
| **Hardware** | AMD Ryzen 9 5900HX, benchmark core isolated with isolcpus and nohz_full |
| **OS** | Linux 6.8.0-136-generic |
| **Toolchain** | rustc 1.98.0-nightly (2026-06-12), Cargo release defaults (opt-level=3, lto=false, codegen-units=16); C++ GCC 11.4.0, Release, -O3 -DNDEBUG |
| **Measured** | 2026-07 |
| **Last commit** | 2026-10-26 |
| **Platforms** | std hosts plus single-core and multi-core no_std targets (AArch64 bare metal) |
| **Install** | cargo add realtime_ndt_scan_matcher |
| **Links** | [repository](https://github.com/tier4/realtime_core) · [documentation](https://docs.rs/realtime_ndt_scan_matcher) · [benchmark](https://arxiv.org/html/2611.33159v1) |

## Verdict

On ten synthetic stress fixtures the Rust engine's worst observed align time was 0.08x to 0.77x of the C++ kernel's (588.1 ms against 988.2 ms on the worst C++ case), and on the 501 frames of an İstanbul replay that do real matching its median was 20.9 ms against 106.5 ms, never exceeding the 100 ms budget that C++ overran. The authors stress that this compares complete implementations (different kd-trees and allocation behaviour), not languages.

**Why tier A:** Code and fixtures are public at a named commit, and the CPU, kernel, rustc and GCC versions and flags are stated; the authors (TIER IV) maintain the Rust port, so it is not independent.

## Use it when

- Lidar localization on a real-time or bare-metal target where the align kernel's worst-case latency matters

## Skip it when

- You need bit-identical results with Autoware's C++ matcher: neighbour order and floating-point sums differ

## How it is fast

Bounded configuration caps points, neighbours per point and iterations, a purpose-built kd-tree replaces FLANN, and the align path avoids the per-point heap allocations the C++ kernel makes on neighbour-returning inputs.

## What it costs

- Hard caps on points and neighbours are part of the engine's contract

## Problems with the evidence

- First-party (TIER IV), one machine
- Most of the stress inputs are constructed worst cases; in the real replay only about 2% of the drive does meaningful matching on a cropped map
- Compares whole implementations, including different kd-trees, not languages in isolation
- The paper measured commit 12f9e9a; the repository has moved on since

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> search-00 978.3 988.2 582.5 588.1 0.60 search-01 691.4 698.2 515.3 535.2 0.77
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> subnormal 102.2 103.1 8.0 8.2 0.08
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> ratio = Rust max / C++ max; values below one favor Rust. Isolated: 3 sessions, 2026-07-20/2026-07-21, isolated pinned core ( taskset -c 2 ), 3000 measured aligns per fixture and engine.
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> all on-map C++ align ( ms \mathrm{m}\mathrm{s} ) 501 501 106.5 129.0 133.3 all on-map Rust align ( ms \mathrm{m}\mathrm{s} ) 501 501 20.9 49.5 57.2
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> Only 501 aligns, distributed across 15 short segments in this prefix and covering approximately 2% of the drive, perform meaningful matching work.
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> The host uses AMD Ryzen 9 5900HX with Radeon Graphics and Linux 6.8.0-136-generic.
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> We compile C++ with c++ (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0 using CMAKE_BUILD_TYPE=Release and -O3 -DNDEBUG . Rust uses rustc 1.98.0-nightly (654079540 2026-06-12) with Cargo release defaults opt-level=3 , lto=false , and codegen-units=16
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> The campaign compares complete deployable implementations under recorded release settings, not languages in isolation
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

> C++ performs about 11 heap allocations per point per derivative pass on neighbor-returning fixtures.
>
> — [arxiv.org/html/2611.33159v1](https://arxiv.org/html/2611.33159v1)

</details>
