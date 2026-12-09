# O3d (@omernach/o3d)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (WebAssembly), TypeScript` · `MIT` · 🟢 active

> Rust/WASM instanced WebGPU renderer: 7x less CPU than three.js per static frame and fewer upload bytes, but the same GPU-inclusive frame time.

| | |
|---|---|
| **Beats** | three.js r186 WebGPURenderer with one InstancedMesh (range-tuned and idiomatic needsUpdate), and a plain JavaScript scene graph |
| **Claimed result** | Apple M5, Chrome 155, 100,000 entities: static orbit CPU P50 0.09 ms vs 0.66 ms three.js (7.0× faster) and 3.09 ms JS graph, but GPU-included P50 4.58 vs 4.61 ms; picking 0.26 ms vs 6.7–6.8 ms (~26×); churn O3d 4.0 ms vs 3.3–3.7 ms for Three.js |
| **Workload** | A 100,000-instance scene (vector cat plus starfield) under five workloads: static orbit, 1% localized animation, 2,000-entity churn per frame, deep-zoom culling and raycast picking; 30 warm-up and 120 measured frames |
| **Metric** | CPU time per frame (P50/P95/P99), GPU-inclusive frame time, bytes uploaded per frame |
| **Hardware** | Apple M5 |
| **OS** | macOS 26.6 |
| **Toolchain** | Chrome 155 headless with Metal WebGPU, cross-origin isolated; three.js r186 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Browsers with WebGPU (Canvas2D fallback in the playground) |
| **Install** | npm install @omernach/o3d |
| **Links** | [repository](https://github.com/omern8878/O3d) · [documentation](https://www.npmjs.com/package/@omernach/o3d) · [benchmark](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md) |

## Verdict

The CPU-side wins are measured and documented: about 7x less CPU per frame than three.js for a static orbit, 1.4x-1.9x for a moving 1% slice and about 26x for picking. But the GPU-inclusive frame time is the same (4.58 ms vs 4.61 ms static, 4.1 vs 4.2-4.3 ms deep zoom), three.js is faster on entity churn, and the picking gap comes from testing bounding spheres instead of triangles, which the authors note a JavaScript graph matches.

**Why tier A:** Public benchmark in the playground and npm script, shared WebGPU device, byte counts at the driver boundary, P50/P95/P99 and machine, OS and browser stated; first-party.

## Use it when

- You render very large instanced scenes where main-thread CPU or upload bandwidth is the limit
- You need per-instance frustum culling, which three.js InstancedMesh does not do

## Skip it when

- Your frame time is GPU-bound: the measured end-to-end frames were equal
- Your scene churns many entities per frame: three.js was faster there

## How it is fast

Per-instance data lives in WebAssembly as structure-of-arrays; only dirty sub-ranges are uploaded, a whole-scene bounding test skips per-instance culling when everything is visible, and picking tests spheres over flat arrays. Most of the gains are data layout and upload discipline; the authors note the picking win is not from WebAssembly itself.

## What it costs

- WebGPU only for the main renderer
- A narrower API than three.js (instanced templates rather than a general scene graph)

## Problems with the evidence

- Sub-millisecond medians move by about ±30% between runs, per the authors
- three.js picks against triangles while O3d picks against bounding spheres, so they return different hits on 7 of 50 queries
- First-party benchmark on one Apple M5

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **Results at 100,000 entities** (P50 CPU time per frame; Apple M5, macOS 26.6, Chrome 155 headless with Metal WebGPU, cross-origin isolated for 5 µs timers):
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> | **O3d (Rust/Wasm SoA + WebGPU)** | 0.09 ms | 0.16 ms | 0.27 ms | 4.58 ms | 64 B | 100,000 | — |
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> | Three.js InstancedMesh (+ addUpdateRange) | 0.66 ms | 0.92 ms | 0.98 ms | 4.61 ms | 64 B | 100,000 | 7.0× faster |
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> An orbiting camera costs O3d **0.09 ms** per frame vs. 0.66 ms for Three.js and 3.09 ms for the JS graph.
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> - **Picking: O3d is ~26× faster than Three.js** (0.26 ms vs. 6.7–6.8 ms per query). The JS scene graph is nearly as fast as O3d (0.30 ms): the win comes from testing spheres over flat data rather than from Wasm itself.
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> Despawning and spawning 2,000 random entities per frame costs O3d 4.0 ms vs. 3.3–3.7 ms for Three.js and 5.1 ms for the JS graph.
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

> On this GPU the end-to-end frame time comes out the same (4.1 ms vs. 4.2–4.3 ms)
>
> — [github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb…](https://github.com/omern8878/O3d/blob/4b0f00951fffacc9a2cc44e4a5d516f003ecb004/README.md)

</details>
