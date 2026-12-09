# WAMR3D

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (WebAssembly), JavaScript` · `MIT` · 🟢 active

> three.js-style 3D engine with a Rust/WASM core: 5.4x three.js WebGL on 50,000 separate meshes (18x only against three's WebGPU path), 2.7x-3.7x instanced.

| | |
|---|---|
| **Beats** | three.js (the default WebGL/WebGPU 3D library for the web), with its WebGPURenderer and WebGLRenderer |
| **Claimed result** | i9-10900X + RTX 2070 SUPER, Chrome 157: 50,000 separate meshes 37.8 fps vs 2.1 fps (three.js WebGPU) and 7.0 fps (three.js WebGL), listed as 18.0× / 5.4×; 100,000 instanced bodies at 3840×2160 41.3 fps vs 11.2 / 12.1 fps (3.7× / 2.7×); Node.js 10,000 batched transform updates 0.692 ms vs 2.667 ms (3.9×) |
| **Workload** | Browser showcase scenes of 2,000-100,000 animated meshes, separate or instanced, at 1280×720 and 3840×2160; Node.js micro-benchmarks of scene-graph operations |
| **Metric** | frames per second and CPU submit time (ms); Node.js median of 25 samples |
| **Hardware** | Intel Core i9-10900X, NVIDIA RTX 2070 SUPER |
| **OS** | Windows |
| **Toolchain** | Chrome 157.0.8103.79 (ANGLE on Direct3D 11), Node.js 24.20; WAMR3D 0.9.5 |
| **Measured** | 2026-11-11 |
| **Last commit** | 2026-11-16 |
| **Platforms** | Browsers with WebGPU or WebGL 2; Node.js for the scene graph |
| **Install** | npm install wamr3d |
| **Links** | [repository](https://github.com/aymen94/wamr3d) · [documentation](https://www.npmjs.com/package/wamr3d) · [benchmark](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md) |

## Verdict

The '18x faster than three.js' headline uses three.js's WebGPU renderer, which ran 50,000 separate meshes at 2.1 fps against 7.0 fps for its own WebGL renderer; against three.js WebGL the same run is 5.4x. Part of that gap is design rather than Rust: WAMR3D merges consecutive draws of the same geometry and material into instanced draws, while three.js issues one draw per mesh. Where three.js also instances (100,000 instanced bodies at 4K) the lead is 2.7x-3.7x, and both hit 60 fps at 2,000 bodies.

**Why tier C:** First-party harness in the repository with CPU, GPU, browser and OS stated, but single runs per configuration on one Windows machine and no independent reproduction.

## Use it when

- You render tens of thousands of separate meshes with a three.js-like API and draw calls are your bottleneck
- You batch transform updates for large scenes

## Skip it when

- Your scene already uses InstancedMesh or is small: the gap narrows to under 4x or disappears at the 60 fps cap
- You make many single small math calls into the low-level API: those run 1.29x-4.04x slower than three.js

## How it is fast

Scene graph, culling, draw ordering and uniform packing run in WebAssembly and are read by the JS host through typed views with no copy; draws are grouped so consecutive meshes with the same geometry, material and key become one instanced draw. three.js submits each Mesh separately, so the separate-mesh scenes mostly measure draw-call batching.

## What it costs

- Explicit destruction of engine objects in the low-level API
- A 777 KiB WebAssembly module

## Problems with the evidence

- The 18x figure compares against three.js's WebGPU renderer, which was 3.3x slower than three.js's own WebGL renderer in the same run
- Single runs on one Windows machine
- Not a complete three.js replacement

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **Renders up to 18× faster than three.js.** *(50,000 separate animated meshes at 1280×720 on WebGPU: 37.8 fps against 2.1 fps for three.js's WebGPU renderer
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/README.md)

> | 50,000 separate meshes, frame rate on WebGPU | 37.8 fps (1280×720), 39.0 fps (3840×2160) | 2.1 / 2.2 fps (WebGPU), 7.0 fps (WebGL) | 18.0× / 5.4× |
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md)

> | 100,000 instanced bodies, 3840×2160, frame rate | 41.3 fps (WebGPU), 33.2 fps (WebGL 2) | 11.2 fps (WebGPU), 12.1 fps (WebGL) | 3.7× / 2.7× |
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md)

> | Node.js: set 10,000 transforms and update, one batched call | 0.692 ms | 2.667 ms | 3.9× |
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md)

> i9-10900X, RTX 2070 SUPER, Chrome 157.0.8103.79 (ANGLE on Direct3D 11), Node.js 24.20, Windows. Single runs, medians.
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md)

> so consecutive draws of one geometry, material and key go out as one instanced draw.
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/ARCHITECTURE.md)

> Single low-level Wasm math calls took 1.29× to 4.04× three.js's time (`bench.txt`)
>
> — [github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b…](https://github.com/aymen94/wamr3d/blob/a5b347390afe8ebd3b0fbf84252e7003043b06b1/BENCHMARKS.md)

</details>
