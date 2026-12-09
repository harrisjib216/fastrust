# ultrachess (Rust chess core compiled to WebAssembly, for JavaScript)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Chess move generation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly, with a TypeScript wrapper` · `MIT` · 🟢 active

> A magic-bitboard chess move generator in Rust/WASM for JavaScript whose ~55x-over-chess.js perft claim compares a bulk-counting perft against a cited chess.js figure.

| | |
|---|---|
| **Beats** | chess.js, the de-facto pure-JavaScript chess library |
| **Claimed result** | Startpos perft depth 6 (119,060,324 nodes) through WASM: Bun 1.3.10 204.9 ms (581.0 Mnps), Node 25.7.0 353.7 ms (336.7 Mnps); chess.js cited at 5-7 Mnps on Node 22; claimed ~55x (Node) and ~95x (Bun) chess.js, ~140x for native Rust (836 Mnps) |
| **Workload** | Perft (legal move-tree node count) from the start position to depth 6, through the npm package's WASM build and natively |
| **Metric** | perft nodes per second |
| **Hardware** | Apple M4 Max, single-threaded |
| **OS** | macOS |
| **Toolchain** | release profile opt-level 3, lto = "fat"; Node 25.7.0, Bun 1.3.10 |
| **Last commit** | 2026-04-18 |
| **Platforms** | Node.js, Bun, Deno and browsers (WASM) |
| **Install** | npm install ultrachess |
| **Links** | [repository](https://github.com/yahorbarkouski/ultrachess) · [documentation](https://www.npmjs.com/package/ultrachess) · [benchmark](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md) |

## Verdict

The ~55x (Node) and ~95x (Bun) multiples divide ultrachess's measured perft rate by a chess.js figure of 5-7 Mnps 'cited from upstream', not measured on the same machine, and ultrachess's perft counts leaf moves by popcount without generating them, a shortcut chess.js's perft does not take. The WASM build is clearly far faster at move generation, but the ratio is not a like-for-like measurement.

**Why tier C:** First-party. The harness, CPU (Apple M4 Max) and runtime versions are stated and leaf counts are checked against reference values, but the chess.js side is a cited number from another machine and Node version.

## Use it when

- Engines, analysis tools or bots in JavaScript that generate millions of positions
- You can adopt its packed-move API rather than chess.js's object API

## Skip it when

- UI code that validates a few moves per user action, where chess.js is already instant
- You need chess.js's exact API without changes: construction is async and moves are integers

## How it is fast

Legal moves are generated with magic bitboards and pin/check masks in Rust compiled to WASM, moves are packed 16-bit integers exposed through a shared Uint32Array instead of JS objects, and perft's last ply counts moves by popcount instead of materializing them.

## What it costs

- A 45 KB brotli WASM module and async initialization
- A different API from chess.js (see COMPAT.md)

## Problems with the evidence

- The chess.js number is cited from upstream (Node 22), not measured in the same harness
- Perft with leaf bulk-counting measures less work per node than chess.js's perft
- Startup requires async WASM instantiation

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - ~55x the perft throughput of chess.js on Node, ~95x on Bun, in a 45 KB brotli WASM + ~10 KB TS bundle
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> Apple M4 Max, single-threaded, min of N trials. Every benchmark gate-runs the full Rust test suite first and refuses to publish numbers from a broken tree. Reproduce with `just bench`. Full methodology in BENCH.md.
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> Startpos perft depth 6 = 119,060,324 nodes. Measured via `await Chess.create()` + `chess.perft(6)`:  | Runtime           | Min ms  | Mnps  | vs native Rust | |-------------------|--------:|------:|---------------:| | **Bun 1.3.10**    |   204.9 | 581.0 |          0.70x | | **Node 25.7.0**   |   353.7 | 336.7 |          0.40x | | [chess.js](https://github.com/jhlywa/chess.js) (pure JS, cited)   | —…
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> | **ultrachess**       |  **836 Mnps** | **1,562 Mnps** |             **1.00x** |
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> **Zero-copy move enumeration.** A single `Uint32Array` view over WASM linear memory holds the generator's output scratch (512 move slots). `moves({ raw: true })` returns a slice of that view without per-call allocation or GC pressure. The same machinery backs perft's leaf-count fast path (`MoveCounter`: popcount target bitboards without materializing any move).
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> Non-Rust context (numbers cited from upstream):  - **chess.js** (npm, pure JS) — ~5–7 Mnps startpos on Node 22.
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/BENCH.md)

> - **~140× faster than chess.js** on native startpos perft.
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/BENCH.md)

> - WASM perft on Bun is **~95×** chess.js; on Node 25 it's **~55×**. Both are
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/BENCH.md)

</details>
