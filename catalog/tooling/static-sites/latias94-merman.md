# merman (Mermaid diagram renderer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Headless Rust implementation of Mermaid parsing, layout and rendering; 33-46x faster than mermaid-cli per SVG export, 1.35-6.58x faster than mermaid.js in-process.

| | |
|---|---|
| **Beats** | mermaid-cli (mmdc 12.2.0), which renders through headless Chromium; in-process, mermaid 13.0.0-alpha.3 and pele 1.13.0 on Node |
| **Claimed result** | Fresh CLI process per diagram, Apple M4 Pro: Flowchart -> SVG 11.58 ms vs mmdc 537.29 ms and Sequence -> SVG 11.67 ms vs 387.95 ms (33x-46x faster than mmdc); Flowchart -> PNG 23.84 ms vs 572.52 ms and Sequence -> PNG 22.05 ms vs 419.90 ms; released 0.11.0 default PNG 397.27 ms. Windows x64 (0.11.0): 77.77 ms Flowchart SVG vs 2,347.97 ms for mmdc. Same-process Node: 1.35x to 6.58x faster than mermaid@13.0.0-alpha.3, cold start 10.18 ms vs 32.15 ms. |
| **Workload** | Rendering frozen official examples (Latin flowchart, sequence diagram, mixed Latin/CJK flowchart) to SVG and PNG, one fresh CLI process per diagram; plus nine one-shot workloads up to 500-node graphs in a running Node process |
| **Metric** | median wall time per diagram (ms), peak RSS |
| **Hardware** | Apple M4 Pro (arm64) |
| **OS** | macOS 27.2.1 |
| **Toolchain** | merman-cli built with --locked --profile dist and the cli-release features; rustc not stated; mmdc 12.2.0 with chrome-headless-shell; Node v26.11.0 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust library and CLI on Linux, macOS and Windows; Node (N-API and WASM), browsers, Python, Swift, Android, Flutter, C/C++ |
| **Install** | cargo install merman-cli (library: cargo add merman) |
| **Links** | [repository](https://github.com/Latias94/merman) · [documentation](https://docs.rs/merman) · [benchmark](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md) |

## Verdict

As a fresh CLI process it renders SVG in about 12 ms against mmdc's 388-566 ms and PNG in 22-68 ms against 420-607 ms, a gap that is mostly Chromium start-up. In the fairer same-process Node comparison its compact mode is still 1.35x to 6.58x faster than mermaid on all nine workloads. The previous release's default PNG path on macOS was nearly as slow as mmdc (397 ms) because of a font scan.

**Why tier C:** First-party but careful: same host, warm-ups, 9 alternating rounds with rotating order, output hashes checked and a JSON receipt published; rustc version not given and one machine.

## Use it when

- Docs builds or CI render many Mermaid diagrams and mmdc's Chromium start-up dominates
- You need Mermaid rendering where no browser or Node is available

## Skip it when

- You need pixel-exact browser output: text measurement, fonts and HTML labels can differ
- Diagram types or options merman has not reached parity on

## How it is fast

Parsing, layout (Dagre/ELK ports and its own Shoal engine) and SVG/PNG painting run as native code in one short-lived process, so an export never launches a browser or JavaScript engine; current builds query fonts on demand from the OS instead of scanning font directories.

## What it costs

- Native font measurement depends on the OS font service; deterministic mode trades metric accuracy for zero font discovery

## Problems with the evidence

- The CLI comparison is dominated by mmdc launching headless Chromium; the in-process gap is 1.35-6.58x
- The Node comparison's fastest lane is merman's Compact output, not the default Mermaid-v12-parity SVG
- One Apple M4 Pro host for the main reports; mmdc rendered the CJK diagram at a different viewport

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Parse, lay out, and render [Mermaid] diagrams for documentation, editor previews, reports, and applications. Merman runs headlessly: its native rendering path needs no browser or JavaScript runtime. Use it as a Rust library, a CLI, or through browser and native bindings.  Merman targets Mermaid **12.4.1** syntax, behavior, and SVG structure. Rendering uses Mermaid's themes by default; custom Merma…
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/README.md)

> Same-host Apple M4 Pro comparison of released `merman-cli v0.11.0` (official `aarch64-apple-darwin` release archive), current `merman-cli` (`dist` profile, `cli-release` features, including on-demand platform discovery for deterministic system painting), and headless Chromium `mmdc 12.2.0` across fresh single-diagram CLI exports in PNG and SVG. [Measurement receipt](2026-12-04-cli-exports-and-font…
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> - **Host:** Apple M4 Pro (`arm64`), macOS `27.2.1` (`26B131`), full system font library
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> - **Schedule:** one fresh child CLI process per diagram; 2 untimed warmups per mode followed by 9 alternating rounds with rotating mode order. Wall latency uses monotonic `perf_counter_ns()`; peak RSS comes from `wait4` (`ru_maxrss`); every output is verified for PNG `IHDR`/`IEND` or SVG labels and SHA-256 repeatability across all 9 rounds.
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> | Scenario | `0.11.0` default (`bounded` + native) | `0.11.0` `--font-measurement deterministic` | Current `--font-system bounded` (control) | Current default (`platform` + native) | Current `--font-measurement deterministic` | `mmdc 12.2.0` | | --- | ---: | ---: | ---: | ---: | ---: | ---: | | Flowchart -> PNG (`family-flowchart`) | `397.27 ms` (`396.56-399.09`) / `458.8 MiB` | `45.68 ms` (`44.45…
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> | Scenario | `0.11.0` default (`deterministic`) | `0.11.0` `--font-measurement native` (`bounded`) | Current default (`deterministic`) | Current `--font-measurement native` (`platform`) | Current `--svg-outlines` (`platform`) | `mmdc 12.2.0` | | --- | ---: | ---: | ---: | ---: | ---: | ---: | | Flowchart -> SVG (`family-flowchart`) | `13.36 ms` / `20.9 MiB` | `390.87 ms` / `454.0 MiB` | **`11.58 m…
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> - Deterministic SVG improved from `12.91-13.87 ms` to **`11.58-12.78 ms`** (`33x-46x` faster than `mmdc`), with `family-flowchart` byte-identical (`33,280 B`) between `0.11.0` and current.
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> - **Windows x64 (`0.11.0` DirectWrite vs. `mmdc 12.2.0`):** See the 2026-11-23 Windows x64 report (`77.77 ms` Flowchart SVG, `99.97 ms` Flowchart PNG vs. `2,347.97 ms` and `2,457.30 ms` for `mmdc`).
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-04-cli-exports-and-fonts.md)

> - **9 of 9 one-shot sweep vs. `mermaid@13.0.0-alpha.3` (async and `renderSync`):** Merman Compact is   **`1.35x` to `6.58x` faster** across all 9 workloads (`chain-500` `2.60x`, `fan-in-500` `3.18x`,   `fan-out-500` `2.76x`), with **`3.16x` faster cold start** (`10.18 ms` vs. `32.15 ms`) and   **`54%` lower peak RSS** (`70.0 MiB` vs. `153.5 MiB`).
>
> — [github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e…](https://github.com/Latias94/merman/blob/3e5774ed63679d3020dfd2b67b314193f2e3ffb9/docs/performance/2026-12-05-dual-lane-and-node-comparison.md)

</details>
