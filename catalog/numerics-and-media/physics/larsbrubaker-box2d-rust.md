# box2d-rust (pure-Rust port of Box2D v3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Physics engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust, bit-exact port of Box2D v3; about 1.25x slower than the C library single-threaded (1.13-1.47x per scene), and it has no multithreading.

| | |
|---|---|
| **Beats** | Box2D v3.1, the C engine it was ported from (reference pinned at commit 56edae7), built with MSVC /O2 and run single-threaded (-w=1), as it would be used from Rust through bindings such as boxdd |
| **Claimed result** | Total ms over each scene's steps, single-threaded, C vs Rust: compounds 3676 vs 4869 (1.32×), joint_grid 5933 vs 6737 (1.14×), junkyard 8829 vs 12003 (1.36×), large_pyramid 3189 vs 4676 (1.47×), many_pyramids 6427 vs 9318 (1.45×), rain 18250 vs 21312 (1.17×), smash 3933 vs 4568 (1.16×), spinner 10468 vs 12097 (1.16×), tumbler 3075 vs 3466 (1.13×), washer 11749 vs 13895 (1.18×). 'Geometric mean ≈ 1.25× slower than C (range 1.13–1.47×)', down from 1.9× at first measurement |
| **Workload** | Box2D v3's benchmark app: ten 2D scenes (compounds, joint_grid, junkyard, large_pyramid, many_pyramids, rain, smash, spinner, tumbler, washer) run for 200 to 1,000 steps each at dt = 1/60 with 4 sub-steps, warm-up step excluded, both builds single-threaded; scenes measured interleaved, C then Rust, keeping the minimum of 2 runs. |
| **Metric** | total time per scene in ms (lower is better), and the Rust/C ratio |
| **Hardware** | Intel Core i7-7660U (2 cores, 4 threads, mobile, 2017), 8 GB RAM |
| **OS** | Windows 10 |
| **Toolchain** | rustc 1.91.0, release profile with fat LTO and codegen-units = 1; C built with MSVC 19.x /O2 (VS 2022 Build Tools) |
| **Measured** | 2026-07-19 |
| **Last commit** | 2026-09-18 |
| **Platforms** | Any Rust target, MSRV 1.77, no dependencies outside wasm32 (where web-time supplies the browser clock); 4-wide SIMD contact solver written as safe [f32; 4] lane code; optional double-precision feature for large worlds; single-threaded |
| **Install** | cargo add box2d-rust |
| **Links** | [repository](https://github.com/larsbrubaker/box2d-rust) · [documentation](https://docs.rs/box2d-rust) · [benchmark](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md#performance) |

## Verdict

box2d-rust does not claim to beat Box2D; it is a line-for-line port that keeps Box2D's results bit-for-bit, and its own measurements put it 1.13x to 1.47x slower than the C library on all ten of Box2D's benchmark scenes, 1.25x slower on the geometric mean. That is single-threaded against single-threaded: the port leaves out Box2D's task system, so against C with worker threads the gap is wider. No comparison with Rapier is published.

**Why tier A:** First-party, but the benchmark is Box2D's own benchmark app plus a public line-for-line Rust port of it (cargo run --release --example benchmark), with the CPU, OS, rustc version, C compiler and flags, the pinned C commit and the measuring method stated.

## Use it when

- You want Box2D v3's behaviour and determinism without a C toolchain, for example for wasm32 or simple cross-compilation, and can give up about a quarter of single-threaded speed.
- You need results that match the C Box2D bit-for-bit, including its cross-platform deterministic trig.

## Skip it when

- Simulation throughput matters and you can link C: Box2D v3 through bindings such as boxdd is 1.13x to 1.47x faster on one thread, and can also use worker threads.
- Your scenes are large pyramids or stacks, where the port trailed C the most (1.45x to 1.47x).
- You want a pure-Rust engine with multithreading, 3D or multibody joints; Rapier covers those.

## How it is fast

It keeps Box2D v3's design: a constraint graph whose colors let contacts be solved four at a time, with C's 4-wide b2FloatW contact-solver kernels ported as lane-wise [f32; 4] code, soft-step sub-stepping, and solver sets that keep sleeping bodies out of the step. The README traces the remaining gap to rustc's auto-vectorized lane loops being slower than C's hand-written SSE2 intrinsics in the pyramid scenes, and to general codegen differences elsewhere.

## What it costs

- About 1.25x slower than the C library on one thread, and no multithreading.
- Tracks a pinned Box2D v3.1 snapshot; upstream fixes have to be ported by hand.
- The default web-time feature breaks instantiation on non-browser wasm hosts unless default features are turned off.

## Problems with the evidence

- Measured by the port's author on one 2017 dual-core laptop that throttles under load; the interleaved C-then-Rust order is meant to bias any drift against Rust, but the absolute times are not comparable across machines.
- C was built with MSVC on Windows; a Clang or GCC build of Box2D, or a Linux run, may give a different ratio.
- Both sides are single-threaded, which is the only mode the port has; Box2D's multithreaded solver is not compared.
- Nothing compares box2d-rust with Rapier or other Rust engines.

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> A pure Rust port of [Box2D v3](https://github.com/erincatto/box2d), Erin Catto's 2D physics engine — exact behavioral match, including cross-platform deterministic math.
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Both run **single-threaded** — the Rust port is serial by design, so C runs with `-w=1` (its serial fallback, no scheduler).
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Intel Core i7-7660U (2C/4T mobile, 2017) · 8 GB RAM · Windows 10 · rustc 1.91.0 (release) vs MSVC 19.x /O2 (VS 2022 Build Tools) · C reference @ submodule pin `56edae7` · updated 2026-07-19.
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> | compounds | 500 | 3676 | 4869 | 1.32× | | joint_grid | 500 | 5933 | 6737 | 1.14× | | junkyard | 800 | 8829 | 12003 | 1.36× | | large_pyramid | 500 | 3189 | 4676 | 1.47× | | many_pyramids | 200 | 6427 | 9318 | 1.45× | | rain | 1000 | 18250 | 21312 | 1.17× | | smash | 300 | 3933 | 4568 | 1.16× | | spinner | 500 | 10468 | 12097 | 1.16× | | tumbler | 750 | 3075 | 3466 | 1.13× | | washer | 500 | 1174…
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Geometric mean ≈ **1.25× slower than C** (range 1.13–1.47×). Progression: 1.9× at first measurement → 1.45× (release-mode validator gating) → 1.25× (SIMD contact solver).
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Pyramid-type scenes (`large_pyramid` / `many_pyramids`, ~1.45×) are    still contact-solver-bound — likely the gap between rustc's autovectorized lane loops and C's    hand-written SSE2 intrinsics in the prepare/solve kernels.
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Multithreading (a work-stealing solver like C's built-in scheduler) is a separate, larger lever — the C version gains ~Nx with workers; the port is serial today by design.
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> Not ported (by design): threading/task system (the port is serial)
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

> This mobile CPU thermally throttles under sustained load
>
> — [github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa…](https://github.com/larsbrubaker/box2d-rust/blob/962426630250b876811b6847afa89b7b9f73b55a/README.md)

</details>
