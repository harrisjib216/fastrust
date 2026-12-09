# svgm (SVG optimizer in Rust, CLI and svgm-node binding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (CLI, with a napi-rs Node.js addon)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust SVG optimizer that matches SVGO's compression within 0.1 points and runs 2.4x faster on a folder in one process; its 19x headline is per-process start-up.

| | |
|---|---|
| **Beats** | SVGO 4.0.1, the standard Node.js SVG optimizer |
| **Claimed result** | README: '19x faster per file, 2.4x in batch mode'; benchmark-results.md: one process per file 633ms vs 12,126ms (median of 3), one process for the folder 119.8ms vs 292.9ms (median of 5); compression 18.1% vs 18.2%; files won 32 vs 66. |
| **Workload** | Optimize 100 real-world SVG logos (902.8 KiB) with default settings, either launching one process per file or one process for the whole folder (svgm -r dir vs svgo -f dir). |
| **Metric** | wall time |
| **Hardware** | Apple Silicon |
| **OS** | macOS |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-23 |
| **Platforms** | Any Rust target for the CLI; Node.js through svgm-node prebuilt binaries |
| **Install** | cargo install svgm, or npm install svgm-node |
| **Links** | [repository](https://github.com/madebyfrmwrk/svgm) · [documentation](https://www.npmjs.com/package/svgm-node) · [benchmark](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md) |

## Verdict

The headline '19x faster' is one process per file (633 ms vs 12,126 ms for 100 logos), which mostly measures Node.js start-up for each SVGO invocation. Optimizing the whole folder in one process, the comparison that reflects build tools and the svgm-node binding, is 2.4x (119.8 ms vs 292.9 ms median), while SVGO still compresses slightly better (18.2% vs 18.1%) and wins 66 of 100 files.

**Why tier C:** First-party; the benchmark script is in the repository and run-by-run times are published, but the 100-logo corpus lives on the author's machine, the hardware is only 'Apple Silicon', and no Node or rustc version is given.

## Use it when

- You optimize SVGs one file per process (pre-commit hooks, per-asset build steps), where avoiding Node start-up gives the large gain
- You want SVGO-equivalent output safety with a faster batch run

## Skip it when

- You need SVGO's plugin ecosystem or custom JavaScript plugins
- Every byte matters: SVGO still wins about two thirds of files on size

## How it is fast

A native binary parses and rewrites the SVG tree in Rust and iterates its passes to a fixed point in one invocation, avoiding Node.js start-up and SVGO's JavaScript AST passes (and the repeated SVGO runs sometimes needed to converge).

## What it costs

- Native binary or addon instead of a pure-JS dependency
- Fewer configuration hooks than SVGO's plugin API

## Problems with the evidence

- Per-file timings are dominated by process start-up, especially Node.js for SVGO
- Corpus not published, so the run cannot be reproduced exactly
- Measured on 'main after 0.4.0', not a tagged release

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Speed** | **19x faster** per file, 2.4x in batch mode | baseline |
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/README.md)

> | Compression | 18.1% | **18.2%** |
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md)

> | Files where tool wins | 32 | **66** |
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md)

> | **Median** | **119.8ms** | **292.9ms** |
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md)

> Per-file mode (one process per file): svgm 633ms, SVGO 12,126ms (median of 3 runs).
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md)

> 100 real-world SVG logos exported from Figma, Illustrator, Inkscape, and svgrepo. 902.8 KiB total original size. Same files, same machine (Apple Silicon). Measured with `scripts/benchmark.py` (batch: median of 5 runs; per file: median of 3 runs).
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/benchmark-results.md)

> svgm (main, after 0.4.0) vs SVGO 4.0.1, same files, same machine.
>
> — [github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b3025…](https://github.com/madebyfrmwrk/svgm/blob/534f08ebe64dca919bf3e2ddc5d7b30259e5bd41/README.md)

</details>
