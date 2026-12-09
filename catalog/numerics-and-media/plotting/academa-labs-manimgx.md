# ManimGX (Manim API on a Rust/wgpu engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Plotting and charts](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust engine (wgpu) with a Python API` · `MIT` · 🟢 active

> Manim-compatible animation engine on Rust and wgpu: five 1080p60 scenes in 3.1 s against 279 s for ManimCE.

| | |
|---|---|
| **Beats** | Manim Community Edition (ManimCE) 0.21.0, the standard Python math-animation library (Cairo renderer); ManimGL 1.7.2 and Blender 5.2.2 as other renderers |
| **Claimed result** | Five scenes, 36.2 s of video: ManimGX 3.078 s vs ManimCE 278.826 s (90.6×), ManimGL 35.284 s (11.5×), Blender Workbench 57.611 s (18.7×); pendulums scene 0.756 s vs ManimCE 4.745 s, orbit scene 1.184 s vs 211.809 s |
| **Workload** | Render five scenes (3D surface with orbiting camera, matrix-vector product, twelve pendulums, planets and moons, linked rings) to 1920x1080 60 fps H.264 MP4 with each engine's own API and renderer, x264 ultrafast CRF 23; time from process launch to finished file. |
| **Metric** | wall time from launch to finished MP4 (mean of 3 runs for ManimGX and ManimGL, single run for ManimCE and Blender) |
| **Hardware** | Apple M4 Pro (12 CPU cores, 24 GB) |
| **OS** | macOS 15.7.9 |
| **Toolchain** | ManimGX 0.1.0 |
| **Measured** | 2026-10-07 |
| **Last commit** | 2026-10-23 |
| **Platforms** | macOS, Linux, Windows; browser via Pyodide |
| **Install** | pip install manimgx |
| **Links** | [repository](https://github.com/academa-labs/manimgx) · [documentation](https://manimgx.academa.ai) · [benchmark](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md) |

## Verdict

Five 1080p60 scenes took 3.08 s in ManimGX against 278.8 s in ManimCE (90.6x) and 35.3 s in ManimGL (11.5x), launch to finished MP4 with every video checked. The total is dominated by one 3D surface scene (211.8 s in ManimCE); per scene the gain over ManimCE ranges from 6.3x (pendulums) to 179x (orbit), still large everywhere.

**Why tier A:** Public scenes, runner and all 45 recorded runs, on a stated Apple M4 Pro with macOS and every engine version given; first-party, and ManimCE and Blender were run once per scene.

## Use it when

- Rendering many or long Manim videos, especially 3D scenes
- Iterating on animations where ManimCE render times block you

## Skip it when

- You depend on ManimCE plugins or features ManimGX's API does not cover

## How it is fast

Renders on the GPU through wgpu with a Rust scene engine instead of ManimCE's CPU Cairo rasterisation in Python, and encodes still stretches once as longer frames.

## What it costs

- Needs a GPU-capable wgpu backend; bundled third-party components under many licences

## Problems with the evidence

- First-party; ManimCE and Blender timed with a single run per scene
- The 90.6x total is dominated by one 3D scene; the smallest per-scene gain over ManimCE is about 6x
- ManimGX encodes held frames once (243 frames instead of 433 for one scene), which other engines do not

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> ManimGX is **90.6× faster than ManimCE**, **11.5× faster than ManimGL**, and **18.7× faster than Blender Workbench**, from launch to finished MP4.
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/README.md)

> | Total | 36.2 s | 3.078 | 35.284 | 278.826 | 57.611 | 601.395 |
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> | Relative to ManimGX | | 1× | 11.5× | 90.6× | 18.7× | 195.4× |
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> | Twelve pendulums (`pendulums`) | 13 s | 0.756 | 16.812 | 4.745 | 19.860 | 165.890 |
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> | Surface and orbiting camera (`orbit`) | 10 s | 1.184 | 6.463 | 211.809 | 16.563 | 220.242 |
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> A scene's time is the mean of three runs for ManimGX and ManimGL, and a single run for ManimCE and each Blender renderer.
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> Measured on October 7, 2026, on an Apple M4 Pro (12 CPU cores, 24 GB of memory) with macOS 15.7.9: ManimGX 0.1.0, ManimGL 1.7.2, ManimCE 0.21.0 and Blender 5.2.2 LTS.
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

> Where the picture holds still, ManimGX encodes it once, as a longer frame
>
> — [github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb…](https://github.com/academa-labs/manimgx/blob/1fb4dd7327bf5ed7d0c40d022c05cb816455ae1d/benchmarks/README.md)

</details>
