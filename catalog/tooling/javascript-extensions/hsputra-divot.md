# divot (diff engine with Node.js and Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (imara-diff, rayon) with napi-rs and PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> A Rust diff engine with a jsdiff-shaped Node API; about 4x faster per line diff than jsdiff through the real addon, and more with its parallel batch API.

| | |
|---|---|
| **Beats** | jsdiff (the 'diff' npm package) v9.0.0, diffLines |
| **Claimed result** | diffLines on 270 jQuery revision pairs: jsdiff 118.96us vs divot npm binding 29.9us per pair (~4.0x); pure Rust ~19.8us (~5.9x); diffLinesMany on 18 cores ~10.5us per pair (~11x vs jsdiff in a loop) |
| **Workload** | Line diffs of 270 consecutive-revision pairs of 8 jQuery source files, each pair run 20 times after a warm-up pass |
| **Metric** | Mean time per diff pair |
| **Hardware** | 18 cores (CPU model not stated) |
| **Toolchain** | Release build of the Node addon (npm run build) |
| **Last commit** | 2026-08-07 |
| **Platforms** | Rust crate; Node addon and Python wheel built from source |
| **Install** | cargo add divot (Node addon: build from source; not on npm) |
| **Links** | [repository](https://github.com/hsputra/divot) · [documentation](https://docs.rs/divot) · [benchmark](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md) |

## Verdict

Measured through the compiled Node addon (not the Rust library alone) on 270 real before/after pairs from jQuery's history, with the FFI cost shown separately: about 4x per diff. The 11x batch figure is labelled as an 18-core parallel throughput number rather than a per-diff speedup. The output is a jsdiff-shaped result from a different engine (imara-diff), so hunks can differ from jsdiff's, and the npm package was not yet published when measured.

**Why tier C:** First-party; benchmark scripts and raw per-pair CSVs are committed, but the CPU model, Node and rustc versions are not given.

## Use it when

- Diffing many files or revisions from Node (PR linting, bulk review tools)
- Hot paths that call diffLines on large files

## Skip it when

- Code that depends on jsdiff producing identical hunks
- Environments that need a published npm package

## How it is fast

imara-diff's interned-token Myers/Histogram implementation replaces jsdiff's linked-list diagonal tracking, and the batch API spreads pairs across cores with rayon.

## What it costs

- Native addon per platform instead of pure JavaScript
- UTF-16 to UTF-8 conversion and JS object construction cost about a third of the per-diff time

## Problems with the evidence

- Not on npm at the time of measurement
- No CPU model or runtime versions
- Different diff engine, so outputs can differ from jsdiff

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | jsdiff v9.0.0 (`diffLines`) | 118.96µs | — |
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md)

> | **divot, via the real npm binding** | **29.9µs** | **~4.0x** |
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md)

> | divot, pure Rust (no FFI) | ~19.8µs | ~5.9x |
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md)

> | **`diffLinesMany`, real npm binding, 18 cores** | **~10.5µs** | **~11x** |
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md)

> Real, measured, reproducible — not projected. 270 before/after pairs extracted from jQuery's actual git history
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/README.md)

> each pair's diff is run 20 times back-to-back and averaged, after an untimed warm-up pass over the full corpus
>
> — [github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf…](https://github.com/hsputra/divot/blob/f82c026e2998c050c3b6cf9d23bf1805f3aaf39f/plots/README.md)

</details>
