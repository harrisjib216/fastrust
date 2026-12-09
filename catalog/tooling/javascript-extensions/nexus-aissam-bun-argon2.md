# bun-argon2 (RustCrypto argon2 as a native addon for Bun and Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (RustCrypto argon2 0.5) with a napi addon and TypeScript API` · `MIT` · 🟢 active

> An Argon2 addon for Bun built on RustCrypto's argon2 that hashed 1.33x faster than the argon2 npm package at a low 4 MB cost setting.

| | |
|---|---|
| **Beats** | the argon2 npm package 0.44 (the reference C implementation through node-gyp), run under Bun |
| **Claimed result** | README (Apple M1 Pro, Bun 1.3.3, memoryCost=4096 KB, timeCost=2, parallelism=1): hash async 3.31 ms vs argon2 (npm) 4.40 ms, verify async 3.28 ms vs 4.35 ms, '1.33x faster'. |
| **Workload** | Argon2id hash and verify of a password with memoryCost 4096 KB, timeCost 2, parallelism 1, async API on both sides. |
| **Metric** | time per operation |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | Bun 1.3.3 |
| **Measured** | 2025-12 |
| **Last commit** | 2025-12-06 |
| **Platforms** | Bun and Node.js on platforms with prebuilt binaries |
| **Install** | bun add bun-argon2 |
| **Links** | [repository](https://github.com/nexus-aissam/bun-argon2) · [documentation](https://www.npmjs.com/package/bun-argon2) · [benchmark](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md) |

## Verdict

The measured 1.33x (3.31 vs 4.40 ms to hash, 3.28 vs 4.35 ms to verify) is small, from one setting with 4 MB of memory, timeCost 2 and parallelism 1, far below the package's own 64 MB / 4-thread default where the memory-hard work dominates. It also leaves out Bun's built-in Bun.password (native Argon2id), the actual default on Bun, and @node-rs/argon2.

**Why tier C:** First-party; benchmark script in the repository with machine and runtime stated (Apple M1 Pro, Bun 1.3.3), but a single low-cost parameter set and no repetition statistics.

## Use it when

- You need Argon2 on Bun with an argon2-npm-like API and the argon2 package's native build is a problem

## Skip it when

- You are on Bun and Bun.password (built in) covers your needs
- You expect a speedup at production cost parameters: only a 4 MB, single-lane setting was measured

## How it is fast

Hashing runs in the RustCrypto argon2 crate inside a napi addon that loads cleanly under Bun, avoiding the node-gyp argon2 package's binding overhead there; at realistic memory costs both are bound by the same memory-hard algorithm.

## What it costs

- Native addon with per-platform binaries

## Problems with the evidence

- One parameter set far below recommended production costs
- Bun.password and @node-rs/argon2 not compared
- No variance or iteration counts in the README

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Tested on Apple M1 Pro with Bun 1.3.3:
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md)

> | Hash (async) | 3.31 ms | 4.40 ms | **1.33x faster** |
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md)

> | Verify (async) | 3.28 ms | 4.35 ms | **1.33x faster** |
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md)

> > Benchmark settings: memoryCost=4096 KB, timeCost=2, parallelism=1
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md)

> | `memoryCost` | `number` | `65536` | Memory usage in KB (64MB default) |
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/README.md)

> "argon2": "^0.44.0",
>
> — [github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fed…](https://github.com/nexus-aissam/bun-argon2/blob/196ae14d80c7a73fe107fee8fedb9eccdd842fd1/package.json)

</details>
