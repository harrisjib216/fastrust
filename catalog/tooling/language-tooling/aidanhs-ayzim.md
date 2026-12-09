# ayzim (Rust rewrite of Emscripten's asm.js optimizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT/NCSA` · 🔴 abandoned

> Drop-in Rust rewrite of Emscripten's asm.js optimizer that its author reports used 2-6x less memory and ran 25-50% faster, for a pipeline Emscripten has since retired.

| | |
|---|---|
| **Beats** | Emscripten's C++ asm.js optimizer ('Emopt', Emscripten 1.36) |
| **Claimed result** | Memory between 2x and 6x lower than Emopt, depending on the passes run; ~25% faster on -O2 (registerize) and ~50% faster on -O3 (registerizeHarder). No figures published. |
| **Workload** | Running Emscripten's asm.js optimizer passes over large asm.js output (the motivating file was about 700MB) |
| **Metric** | peak memory and run time |
| **Measured** | 2016-11 |
| **Last commit** | 2017-04-07 |
| **Platforms** | Linux and Windows (CI on Travis and AppVeyor); master needs a 2017 nightly toolchain |
| **Install** | cargo install ayzim (built with nightly-2017-03-03) |
| **Links** | [repository](https://github.com/aidanhs/ayzim) · [benchmark](https://github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72b7c/README.md) |

## Verdict

The README reports 2x to 6x lower memory and ~25% (-O2) to ~50% (-O3) faster runs than Emopt, from the author's own builds with no published data. The asm.js optimizer it replaces belonged to Emscripten's fastcomp pipeline, which has since been dropped for the LLVM WebAssembly backend and Binaryen, and ayzim has not been touched since 2017.

**Why tier D:** First-party and anecdotal ('I've seen'); compare.sh times both binaries, but no inputs, results or machine are published.

## Use it when

- You are stuck maintaining an old fastcomp-era Emscripten build of a very large asm.js file

## Skip it when

- Any current Emscripten toolchain: the asm.js optimizer pipeline it replaces is gone

## How it is fast

A pass-for-pass rewrite of the C++ optimizer in Rust; the README credits most of the gain to lower memory use and notes that Emopt suffers on Windows from features missing in MSVC.

## What it costs

- The README notes minor output differences from Emopt and that it is probably a little buggy

## Problems with the evidence

- No published measurements, inputs or hardware
- Tied to Emscripten 1.36-era asm.js output and a 2017 nightly Rust

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Ayzim consumes significantly less memory than Emopt - I've seen between 2x and 6x reduction depending on the passes I was running
>
> — [github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72…](https://github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72b7c/README.md)

> Ayzim also happens to be a bit faster - ~25% faster on `-O2` (when registerize is used) and ~50% faster on `-O3` (when registerizeHarder is used).
>
> — [github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72…](https://github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72b7c/README.md)

> Ayzim is a rewrite of the [Emscripten asm.js optimizer](https://github.com/kripken/emscripten/tree/1.36.0/tools/optimizer) (referred to here as 'Emopt') in Rust (from C++).
>
> — [github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72…](https://github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72b7c/README.md)

> Master currently needs: `rustup default nightly-2017-03-03`
>
> — [github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72…](https://github.com/aidanhs/ayzim/blob/e0a0b680f61b3668bf2bebfd47f961d966b72b7c/README.md)

</details>
