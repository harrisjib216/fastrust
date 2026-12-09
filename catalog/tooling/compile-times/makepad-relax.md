# Relax (JIT compiler and live runtime for Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> AI-built JIT runtime that runs Cargo packages from source without rustc: a game's first frame in 11 s vs a ~3 min build, but optimized code still trails native LLVM on some workloads.

| | |
|---|---|
| **Beats** | cargo + rustc (LLVM): a full build before the first run, cargo check for type checking, and cargo build --release (generic and -C target-cpu=native) for runtime speed |
| **Claimed result** | Large 3D game to first frame: 11 s from source vs ~3 min build (~16× faster); second run 1.15 s; incremental check 0.93 s vs cargo check 1.59 s (1.71× faster) on leaf edits. Steady-state optimized code vs stock --release: 0.855× x64 geomean over 8 workloads (1.17× faster), 1.038× arm64. Vs -C target-cpu=native: html_parse 0.789× (1.27× faster), model_build 1.245× x64 / 1.340× arm64, markdown_parse 1.176×. Earlier 21-workload geomean: 1.12× (x64 vs stock) to 1.25× slower |
| **Workload** | Time to first frame of a Makepad 3D game and a small app; incremental relax check vs cargo check on Makepad crates; steady-state runtime of 8 real-world workloads and a 36-kernel suite after JIT tier-up |
| **Metric** | wall time to first frame; check latency; steady-state time ratio vs rustc release builds (median of 3 rounds) |
| **Hardware** | M4 MacBook (edit-run numbers); drained 8-core desktop CPU (x64) and Apple Silicon laptop (arm64) for runtime |
| **OS** | macOS arm64 and Linux x86-64 |
| **Toolchain** | Relax O3 vs cargo build --release, generic and -C target-cpu=native |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86-64 Linux and AArch64 macOS; Windows untested |
| **Install** | Build from the repository (one Rust library, no crates.io dependencies) |
| **Links** | [repository](https://github.com/makepad/relax) · [documentation](https://makepad.github.io/relax/) · [benchmark](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md) |

## Verdict

The edit-run claims are about latency to a first frame, not equal work: Relax starts running in 11 s against a '~3 min build' that is not itemized, and it compiles functions lazily. Incremental relax check beats cargo check on leaf edits (0.93 s vs 1.59 s), but cold checks are slower. On optimized-code speed the README's own methodology calls -C target-cpu=native the like-for-like baseline, and there Relax ranges from 1.27x faster (html_parse) to 1.245x slower (model_build); the 1.17x 'faster than stock --release' geomean compares against a generic-CPU build. Numbers change weekly (the project page still quotes 1.12x slower) and it is an AI-generated reimplementation of Rust.

**Why tier C:** First-party; benchmark sources ship in the repository but the hardware is described only as an M4 MacBook, a drained 8-core desktop CPU and an Apple Silicon laptop, with 3-round medians.

## Use it when

- Your edit-run loop is dominated by rebuild and relink time, as in a large Makepad app
- You want live patching of function bodies while keeping program state

## Skip it when

- You ship the binary: the project says to release with cargo build --release
- You depend on crates Relax doesn't run yet, or need rustc's safety guarantees
- You compare cold type checks: relax check is still slower than cargo check there

## How it is fast

Relax parses and type-checks Rust itself, compiles each function when it is first called, borrow-checks in the background, optimizes hot functions while the program runs and patches edited functions into the running process, so no full build, LLVM pass pipeline or link happens before the program starts.

## What it costs

- More memory than a native binary: compiler, caches and every code version live in the process
- An AI-generated reimplementation of Rust whose correctness depends on its own checks

## Problems with the evidence

- The '~3 min build' baseline is approximate and from one project
- Runtime numbers are steady state after tier-up, excluding JIT warm-up
- The headline runtime geomean compares with a generic-CPU release build although Relax always targets the host CPU
- Figures change between README revisions; the project page lags the README

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | **Large 3D game, clean checkout → first frame** | ~3 min build, then start | **11 s** straight from source on an M4 MacBook (**~16× faster** to first frame) |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | **Same game, second run → first frame** | start the built binary | **1.15 s** warm on an M4 MacBook
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | **Incremental type and borrow check** | `cargo check` (**1.59 s** on `makepad-widgets-core` leaf edits) | `relax check` (**0.93 s — 1.71× faster**;
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | **Geomean (8 refreshed workloads)** | **0.98× → 0.855×** | **1.17× faster** | **1.21× → 1.038×** | **0.96×** |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | HTML parse (`html_parse`) | 0.89× → **0.789× (1.27× faster)** | 1.11× → **0.843× (1.19× faster)** |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | Markdown parse (`markdown_parse`) | 1.31× → **1.176×** | 1.56× → **1.118×** |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | 3D model build (`model_build`) | 2.04× → **1.245×** | 1.92× → **1.340×** |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> | **Geomean (21, 2026-11-12)** | **1.12×** | **1.22×** | **1.24×** | **1.25×** |
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> **Methodology.** x64: drained 8-core desktop CPU, Linux; arm64: drained Apple Silicon laptop, macOS. Stock is `cargo build --release` for a generic CPU; native is `--release` with `-C target-cpu=native`. Relax is timed in its default mode, in steady state after tier-up (median of 3 rounds, bit-exact checksum verification on every workload). Relax always compiles for the host CPU it runs on, so nat…
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> cold checks still take longer and use more memory than `cargo check`
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> It is an AI-generated re-implementation of the Rust programming language
>
> — [github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb…](https://github.com/makepad/relax/blob/044548143c2c52f8a9b96765ab65a630052bb6fc/README.md)

> slower: 1.12× the time on x64, 1.24× on arm64 (geomean of 21 workloads)
>
> — [makepad.github.io/relax/](https://makepad.github.io/relax/)

</details>
