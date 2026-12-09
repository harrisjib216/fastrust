# Jolteon (headless 3D renderer for AI agents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [3D rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> 1 MB Rust renderer for agent pipelines; its 7x lead over headless Blender pits its GPU path tracer against Cycles on the CPU, and CPU to CPU it was 2x to 6.9x faster per process.

| | |
|---|---|
| **Beats** | Blender 5.3.0 run headless (blender -b) with Cycles on the CPU (OIDN denoising on) or EEVEE-Next, and Three.js 0.187 in headless Chrome |
| **Claimed result** | Apple M1: Studio 1024² cold-start still, Blender 5,308 ms vs Jolteon CPU 348 ms ('15.3× / 9.5× faster' vs Blender and Three.js); Studio 512² path trace 32 spp, Blender Cycles CPU 5,116 ms vs Jolteon CPU 2,561 ms and Metal 3 725 ms ('7.1× faster'); ToyCar 32 spp 2,887 ms vs CPU 420 ms and Metal 407 ms; Sponza 32 spp 13,617 ms vs CPU 5,370 ms and Metal 4,264 ms. Blender's internal render time on Studio Cycles: 4056.0 ms of 5116.0 ms wall. |
| **Workload** | Rendering Studio, Khronos ToyCar (109K triangles) and Crytek Sponza (262K triangles) glTF scenes to PNG at 512² or 1024², 32 samples per pixel for path tracing, each as a fresh process |
| **Metric** | wall time per process (ms) and peak RSS |
| **Hardware** | Apple M1 |
| **OS** | macOS (arm64) |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS (CPU and Metal 3), Linux (CPU and Vulkan), WebAssembly |
| **Install** | cargo build --release (add --features gpu for Metal or Vulkan) |
| **Links** | [repository](https://github.com/wrong-nebula/jolteon) · [documentation](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/bench/README.md) · [benchmark](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md) |

## Verdict

The headline '7.1× faster' path-tracing figures put Jolteon on the M1's GPU (Metal 3) against Blender Cycles on the CPU, and every Blender time is a whole blender -b process including start-up. CPU against CPU, Jolteon took 2,561 ms vs 5,116 ms (2.0x) on Studio, 420 ms vs 2,887 ms (6.9x) on ToyCar and 5,370 ms vs 13,617 ms (2.5x) on Sponza; on Blender's own render timer, Studio was 4056.0 ms vs 2527.2 ms (1.6x) (derived from page data). The 15.3x cold-start still compares Jolteon's 'fast' engine with Blender's EEVEE, and image quality against Blender was not compared.

**Why tier C:** First-party; the harness (bench/bench_vs_blender_threejs.py) and JSON results are committed and the machine is named, but each figure is a single run, engines and settings differ between tools, and no toolchain is given.

## Use it when

- An agent or pipeline renders many small previews as separate processes, where Blender's start-up dominates
- You need headless rendering without installing Blender or Chromium

## Skip it when

- You need Blender's or Cycles' feature set, material fidelity or production output
- Your renders are long enough that process start-up does not matter

## How it is fast

A single small static binary with no Python, scene-graph or add-on start-up, so a cold process renders in hundreds of milliseconds; its own CPU and Metal 3 path tracers with denoising networks of a few kilobytes, and an optional worker mode that keeps the GPU device open between requests.

## What it costs

- A new renderer (0.1.0) with far fewer features than Blender
- Its own scene language (Jolteon-Pipe) rather than .blend workflows

## Problems with the evidence

- The 7.1x path-tracing figures compare Jolteon on the GPU with Blender Cycles on the CPU
- Blender times include launching blender -b; its own render timer reports 4056.0 ms of the 5116.0 ms Studio run
- The cold-start still compares different engines (Jolteon 'fast' vs Blender EEVEE-Next)
- Blender Cycles ran with OIDN denoising on; output images were not compared for quality
- Single runs on one Apple M1

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Every number below is measured live on **Apple M1 (`macOS arm64`)** and backed by reproducible harnesses and committed JSON results in `bench/`.
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md)

> | **Cold-Start Still `1024²` (Studio)** | 5,308 ms (`401 MB` RSS) | 3,315 ms (`769 MB` RSS) | **348 ms** CPU (`119 MB` RSS) | **15.3× / 9.5× faster** | | **Path Trace `512²` (Studio 32 spp)** | 5,116 ms (`574 MB` RSS) | *No built-in path tracer* | **725 ms** Metal 3 (`52 MB` RSS) | **7.1× faster · 11× less RAM** |
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md)

> | **Studio `512²` PT 32 spp** | 5,116 ms (`574 MB`) | *N/A (raster only)* | **2,561 ms** (`35 MB`) | **725 ms** (`52 MB`, `PASS`) | | **ToyCar `109K` PT 32 spp (`512²`)** | 2,887 ms (`752 MB`) | *N/A (raster only)* | 420 ms | **407 ms** (`178 MB`, `PASS`) |
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md)

> | **Sponza `262K` PT `512²` (8 / 32 spp)** | 13,617 ms (`896 MB`, 32 spp) | *N/A (raster only)* | 5,370 ms (32 spp) | **1,642 ms / 4,264 ms** (`422 MB`, `PASS`) |
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md)

> Blender `Cycles` timings use CPU with OIDN denoiser; `EEVEE-Next` uses macOS Metal windowserver.
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/README.md)

> "task": "Studio Cycles CPU 32spp",       "res": "512x512",       "rc": 0,       "wall_ms": 5116.0,       "render_ms": 4056.0,
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/bench/results/vs_blender_threejs.json)

> "task": "Studio PT 32spp (cold)",       "res": "512x512",       "rc": 0,       "wall_ms": 2560.5,       "render_ms": 2527.2,
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/bench/results/vs_blender_threejs.json)

> rc, wall, rss, out, err = run_timed([BLENDER, "-b", "--python-exit-code", "1", "-P", b_studio, "--", mode, dev, res, spp, out_p])
>
> — [github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad…](https://github.com/wrong-nebula/jolteon/blob/9c8e39de6ce9875bf9a58c1df6aaad254bfb721c/bench/bench_vs_blender_threejs.py)

</details>
