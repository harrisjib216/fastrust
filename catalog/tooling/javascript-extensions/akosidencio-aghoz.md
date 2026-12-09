# aghoz (resumable, authorized server-to-client event streams with a Rust protocol core; @aghoz/nest, @aghoz/fastify and others on npm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust core behind a C ABI, TypeScript packages for Node` · `MIT OR Apache-2.0` · 🟢 active

> An event-stream library whose authors measured its Rust/Wasm hot path at 0.65-1.38x plain JavaScript in Node and chose Rust for correctness across languages, not speed.

| | |
|---|---|
| **Beats** | The same event-hub hot path (id assignment, topic validation, frame encoding, history ring, subscriber matching) written in plain JavaScript, run on Node 22 |
| **Claimed result** | DECISIONS.md D2 (wasm vs JS ops/s): 200 B, 0 subscribers 348k vs 253k (1.38x); 200 B, 100 subscribers 233k vs 201k (1.16x); 200 B, 1000 subscribers 37k vs 45k (0.83x); 2 KB, 100 subscribers 48k vs 74k (0.65x). Rust logic alone 434k ops/s; 46% lost to marshalling. |
| **Workload** | A minimal publish hot path (ids with monotonicity rule, topic validation, frame encoding with payload segmentation, byte-bounded history ring, subscriber matching) at 200 B and 2 KB payloads with 0-1,000 subscribers. |
| **Metric** | publishes per second (ops/s) |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | Node 22.22.2; wasm-pack --release with lto = true |
| **Measured** | 2026-08-13 |
| **Last commit** | 2026-09-04 |
| **Platforms** | Node.js (Express, Fastify, NestJS) servers; React, Vue, Svelte clients |
| **Install** | npm install @aghoz/nest (or @aghoz/fastify, @aghoz/client) |
| **Links** | [repository](https://github.com/akosidencio/aghoz) · [benchmark](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/DECISIONS.md) |

## Verdict

The authors measured a Rust core compiled to Wasm and called from Node against a plain JavaScript hub that produces byte-identical frames: Wasm wins only with tiny payloads and few subscribers (1.38x at 200 B with none, 1.16x with 100) and loses at 1,000 subscribers (0.83x) and at a realistic 2 KB payload (0.65x). The Rust logic alone is 2.2x faster (434k vs 201k ops/s), but copying strings into and out of linear memory loses 46% of it. The README says plainly that Rust was chosen for one shared implementation across languages, 'Not for speed'.

**Why tier C:** First-party spike with an equivalence gate and the script in the repository; Node 22.22.2 and wasm-pack release with LTO stated, but hardware only as 'Apple Silicon'.

## Use it when

- You want one conformance-tested protocol core shared by Node, Python, Go and Ruby hubs

## Skip it when

- You are choosing it for Node throughput: the measured Wasm path is slower than JavaScript at realistic payloads

## How it is fast

It is not: the Rust logic is 2.2x faster in isolation, but each publish copies payload strings into Wasm linear memory and the frame back out, which costs 46% at 200 B and more at larger payloads.

## What it costs

- Native core adds a prebuild matrix compared with the pure-TypeScript hub

## Problems with the evidence

- Spike measurement from August 2026 on unspecified Apple Silicon; the shipped core uses a C ABI with napi rather than the measured Wasm build
- Both paths have about two orders of magnitude of headroom over typical publish rates

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Apple Silicon, Node 22.22.2, `wasm-pack --release` with `lto = true`:
>
> — [github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00…](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/DECISIONS.md)

> | 200 B payload, 0 subscribers | 348k | 253k | **1.38x** | | 200 B payload, 100 subscribers | 233k | 201k | **1.16x** | | 200 B payload, 1000 subscribers | 37k | 45k | **0.83x** | | 2 KB payload, 100 subscribers | 48k | 74k | **0.65x** |
>
> — [github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00…](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/DECISIONS.md)

> rust logic only, no boundary crossing    434k ops/s wasm as called from node                 233k ops/s   ← 46% lost to marshalling plain javascript                         201k ops/s
>
> — [github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00…](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/DECISIONS.md)

> ## Why Rust?  Not for speed.
>
> — [github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00…](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/README.md)

> the Rust logic is genuinely 2.2x faster, but marshalling strings across the boundary gives all of it back and then some (0.65x at 2 KB payloads).
>
> — [github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00…](https://github.com/akosidencio/aghoz/blob/992e4eed0f393b5289d7d15c8ab4efa00dae075e/README.md)

</details>
