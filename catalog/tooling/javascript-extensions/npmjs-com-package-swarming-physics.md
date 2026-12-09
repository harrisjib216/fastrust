# swarming-physics (Rust/WASM Barnes-Hut force simulation for graph layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust compiled to WebAssembly (wasm-pack), run in a Web Worker` · `Proprietary (LICENSE: all rights reserved)` · ⚪ unknown

> A WASM Barnes-Hut force simulation sold as 3-5x faster than d3-force-3d, with a rounded table that actually implies 3.3-8x and no published benchmark code.

| | |
|---|---|
| **Beats** | d3-force-3d, the pure-JavaScript force simulation |
| **Claimed result** | npm README: '3-5× faster physics than the pure-JavaScript d3-force-3d implementation'; per tick JS vs WASM: 1,000 nodes ~1 ms vs ~0.3 ms, 5,000 ~8 ms vs ~2 ms, 10,000 ~30 ms vs ~6 ms, 20,000 ~120 ms vs ~15 ms. |
| **Workload** | One simulation tick of a 3D force-directed graph (Barnes-Hut charge, link springs, centering, collision) at 1,000 to 20,000 nodes; edge counts and settings not stated. |
| **Metric** | time per tick (lower is better) |
| **Platforms** | Browsers and Node.js with WebAssembly; falls back to JavaScript without it |
| **Install** | npm install swarming-physics |
| **Links** | [documentation](https://www.npmjs.com/package/swarming-physics) · [benchmark](https://cdn.jsdelivr.net/npm/swarming-physics@0.1.0/README.md) |

## Verdict

The README claims '3-5× faster' than d3-force-3d, but its own table of approximate per-tick times (~1 vs ~0.3 ms at 1,000 nodes up to ~120 vs ~15 ms at 20,000) works out to about 3.3x to 8x (derived from page data), so the table and the headline disagree. The numbers are rounded, with no benchmark code, browser, machine or parameter settings, and the package has no public repository.

**Why tier D:** Approximate first-party numbers in the npm README; no benchmark code, environment or public repository.

## Use it when

- You already use the swarming graph component and can test its WASM physics against d3-force-3d on your own graphs

## Skip it when

- You need an open-source license: the package's LICENSE reserves all rights
- You need verified numbers: none are reproducible

## How it is fast

Charge forces use an octree Barnes-Hut approximation in Rust/WASM over flat Float64Array positions, run off the main thread in a Web Worker, instead of d3-force-3d's per-node JavaScript objects.

## What it costs

- Proprietary license
- Asynchronous WASM initialisation and a worker

## Problems with the evidence

- Approximate (~) numbers with no code, browser, hardware or edge counts
- Headline 3-5x does not match the table's 3.3-8x ratios
- d3-force-3d also uses a Barnes-Hut octree, so the gap is implementation overhead rather than algorithm

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Provides 3-5× faster physics than the pure-JavaScript d3-force-3d implementation.
>
> — [cdn.jsdelivr.net/npm/swarming-physics@0.1.0/README.md](https://cdn.jsdelivr.net/npm/swarming-physics@0.1.0/README.md)

> | 1,000  | ~1 ms/tick        | ~0.3 ms     | | 5,000  | ~8 ms/tick        | ~2 ms       | | 10,000 | ~30 ms/tick       | ~6 ms       | | 20,000 | ~120 ms/tick      | ~15 ms      |
>
> — [cdn.jsdelivr.net/npm/swarming-physics@0.1.0/README.md](https://cdn.jsdelivr.net/npm/swarming-physics@0.1.0/README.md)

> All rights reserved.
>
> — [cdn.jsdelivr.net/npm/swarming-physics@0.1.0/LICENSE](https://cdn.jsdelivr.net/npm/swarming-physics@0.1.0/LICENSE)

</details>
