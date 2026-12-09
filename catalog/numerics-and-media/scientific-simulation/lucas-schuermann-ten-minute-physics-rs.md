# ten-minute-physics-rs (Rust/WASM ports of the Ten Minute Physics demos)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust/WebAssembly ports of Matthias Müller's Ten Minute Physics demos, which the author says often run about 3x faster than the JavaScript originals in Chrome.

| | |
|---|---|
| **Beats** | Matthias Müller's original Ten Minute Physics demos in plain JavaScript |
| **Claimed result** | many Rust versions run ~3x faster than the source pure JavaScript implementations, in Chrome on an M1 Max MacBook |
| **Workload** | Interactive physics demos (position-based dynamics: cloth, soft bodies, fluids, particles) stepped in WebAssembly and rendered with WebGL/three.js |
| **Metric** | simulation speed (unspecified; frame or step time) |
| **Hardware** | Apple M1 Max MacBook |
| **OS** | macOS (Chrome) |
| **Measured** | 2023-01 |
| **Last commit** | 2023-11-19 |
| **Platforms** | Web browsers (WebAssembly + WebGL) |
| **Install** | Clone the repository, then npm install && npm run serve (builds with wasm-pack) |
| **Links** | [repository](https://github.com/lucas-schuermann/ten-minute-physics-rs) · [benchmark](https://github.com/lucas-schuermann/ten-minute-physics-rs/blob/e5c448022c802906ae9d1ec2d428861981dd0ea7/README.md) |

## Verdict

The README's only figure is that "many" of the Rust/WebAssembly ports run about 3x faster than the original JavaScript demos in Chrome on an M1 Max; there are no per-demo numbers, no method, and no statement of which demos are not faster.

**Why tier D:** A single directional multiplier in the README, first-party, with the browser and machine named but no measurements published.

## Use it when

- Learning how to structure a WASM physics step with zero-copy rendering from JavaScript

## Skip it when

- You need a physics engine: these are self-contained demos, not a library
- You need evidence of the speedup for a particular simulation: none is published per demo

## How it is fast

Simulation state lives in Rust as contiguous glam vectors compiled to WebAssembly; JavaScript renders straight from views into the WebAssembly memory, so no per-frame copying or object allocation.

## What it costs

- A WASM build step (wasm-pack, webpack) instead of plain JavaScript

## Problems with the evidence

- No per-demo measurements, method or browser version; "many" implies some demos are not faster
- Measured in early 2023 (the claim was added in January 2023); browser JavaScript engines have improved since
- Author-reported

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> `ten-minute-physics-rs` reimplements Matthias Müller's ["Ten Minute Physics"](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) demos in Rust with WASM + WebGL. Compared with the source pure Javascript implementations, many Rust versions run *~3x faster* in Chrome on an M1 Max MacBook.
>
> — [github.com/lucas-schuermann/ten-minute-physics-rs/blob/e5c448022c80…](https://github.com/lucas-schuermann/ten-minute-physics-rs/blob/e5c448022c802906ae9d1ec2d428861981dd0ea7/README.md)

> Memory is shared between the WASM instance and JS via [WebAssembly.Memory](https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface/Memory) and Rust helper methods which return pointers to contiguous memory locations.
>
> — [github.com/lucas-schuermann/ten-minute-physics-rs/blob/e5c448022c80…](https://github.com/lucas-schuermann/ten-minute-physics-rs/blob/e5c448022c802906ae9d1ec2d428861981dd0ea7/README.md)

</details>
