# rtbvh (ray-tracing BVH)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> SAH/binned BVH with 4-wide MBVH and ray packets, 1.4x to 5.8x faster than bvh 0.5 on a teapot, partly because bvh 0.5 was run without closest-hit culling.

| | |
|---|---|
| **Beats** | The bvh crate 0.5 (BVH::build and traverse_iterator) |
| **Claimed result** | Single-threaded rays: binned BVH 4.704701 vs bvh-0.5 3.3089666 million rays/s (1.4x, derived from page data); MBVH 5.970805 (1.8x, derived from page data); packets 19.304125 (5.8x, derived from page data). 32 threads: MBVH 125.44958 vs bvh-0.5 46.43515 million rays/s; construction 3.81 ms (binned) vs 10.832 ms |
| **Workload** | Trace 100 million camera rays (1000x1000 x 100 frames) against a ~6,300-triangle teapot, single-threaded and with 32 rayon threads |
| **Metric** | million rays per second; BVH construction time |
| **Hardware** | AMD Ryzen 9 5950X (16 cores, 32 threads) |
| **Measured** | 2021 |
| **Last commit** | 2021-07-06 |
| **Platforms** | x86-64 and other targets supported by glam; C/C++ FFI library included |
| **Install** | cargo add rtbvh |
| **Links** | [repository](https://github.com/meirbon/rtbvh) · [documentation](https://docs.rs/rtbvh) · [benchmark](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/README.md) |

## Verdict

On a 6,320-triangle teapot and 100 million primary rays on a Ryzen 9 5950X, rtbvh's binned-SAH BVH traces 4.70 million rays per second single-threaded against 3.31 for bvh 0.5, its MBVH 5.97, and 4-wide packets 19.3. The comparison is uneven: rtbvh's iterator shortens ray.t on every hit and culls farther nodes, while the bvh 0.5 loop traverses with a separate, never-shortened Ray and visits every box the ray passes. The bvh crate has had many releases since 0.5 and rtbvh has been idle since July 2021.

**Why tier C:** First-party example benchmark in the repository with the CPU stated; no toolchain or OS.

## Use it when

- Closest-hit ray traversal on triangle meshes in a CPU renderer

## Skip it when

- You need a maintained crate: compare against current bvh releases first

## How it is fast

Spatial and binned SAH builders, a 4-wide MBVH whose node tests use SIMD, 4-ray packets, and traversal that culls nodes beyond the current closest hit.

## What it costs

- Unmaintained since 2021
- glam-based API

## Problems with the evidence

- bvh 0.5 side traverses with an unshortened ray, so it cannot cull by closest hit
- One 6,320-triangle scene
- bvh 0.5 is several releases old

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> In a scene with a teapot of ~6300 triangles, an AMD 16-core 5950x achieves the following performance:
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/README.md)

> Bvh construction with binned sah type of 6320 primitives took 3.81 ms Single-threaded rays: 100000000 rays in 21255.336 ms, 4.704701 million rays per second
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/README.md)

> Mbvh construction took 1.156 ms Single-threaded rays: 100000000 rays in 16748.16 ms, 5.970805 million rays per second 32 threads rays: 100000000 rays in 797.133 ms, 125.44958 million rays per second Single-threaded packets: 100000000 rays in 5180.24 ms, 19.304125 million rays per second
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/README.md)

> bvh-0.5 of 6320 primitives construction took 10.832 ms Single-threaded rays: 100000000 rays  in 30220.916 ms, 3.3089666 million rays per second 32 threads rays: 100000000 rays in 2153.541 ms, 46.43515 million rays per second
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/README.md)

> let r = bvh::ray::Ray::new(                 (*ray.origin.as_ref()).into(),                 (*ray.direction.as_ref()).into(),             );              for triangle in bvh.traverse_iterator(&r, &primitives) {                 let _result = triangle.intersect(ray);
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/examples/benchmark.rs)

> if t > ray.t_min && t < ray.t {             ray.t = t;
>
> — [github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc6022978…](https://github.com/meirbon/rtbvh/blob/607a2056d7173868d7c5da4abe81fc602297817d/src/builders/spatial_sah.rs)

</details>
