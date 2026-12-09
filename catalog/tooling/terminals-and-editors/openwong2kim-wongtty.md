# wongtty (Rust terminal engine for wasm and N-API, with an xterm.js-compatible Terminal API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> An Alacritty-based terminal engine in wasm with the xterm.js API: about 3.5x less renderer memory for many panes and 2.7-8x faster parsing than xterm.js headless, but slower whole-buffer text reads.

| | |
|---|---|
| **Beats** | xterm.js 6.1 (@xterm/xterm with @xterm/addon-webgl in the browser, @xterm/headless in Node), the standard web terminal emulator |
| **Claimed result** | Node, 120x40, 10,000 lines scrollback, MiB/s (wasm / N-API vs xterm.js headless): log lines 318 / 499 vs 96; truecolor 548 / 743 vs 142; Hangul/CJK/emoji 252 / 319 vs 101; scrolling region 337 / 503 vs 41. Chrome, 20 panes flat out: log lines 148 vs 90, scrolling region 168 vs 40, Hangul 103 vs 93. Memory, 17 panes x 10,000 lines: renderer +119 MB vs +413 MB, JS heap 3 MB vs 41 MB. xterm.js is faster at whole-buffer text (5–26×). |
| **Workload** | Feeding 8 MiB of generated terminal output (log lines, truecolor cells, CJK, cursor jumps, scrolling regions) to 120x40 terminals with 10,000 lines of scrollback; many-pane browser pages |
| **Metric** | parse throughput (MiB/s); process memory growth (MB) |
| **Hardware** | Apple M4 (4 performance + 6 efficiency cores, 16 GB) |
| **OS** | macOS 15.6 |
| **Toolchain** | rustc 1.99.1, release with LTO; Node 22; system Chrome on the GPU; xterm.js 6.1 betas |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-12-04 |
| **Platforms** | WebAssembly (browser, Electron, Node); N-API binding; Rust crate |
| **Install** | npm install wongtty |
| **Links** | [repository](https://github.com/openwong2kim/wongtty) · [documentation](https://www.npmjs.com/package/wongtty) · [benchmark](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md) |

## Verdict

The README states its numbers carefully, including where xterm.js wins. Its main claim is memory: with 17 panes of 10,000 lines, the renderer process grows +119 MB against +413 MB. On speed, the wasm engine parses 2.7x to 8x faster than xterm.js headless in Node (log lines 318 vs 96 MiB/s, scrolling region 337 vs 41). With 20 browser panes running flat out the margin narrows to 1.1x to 4.2x (Hangul 103 vs 93 MiB/s), and at an agent's pace both draw 60 fps. xterm.js stays 5-26x faster at whole-buffer text and at searching for a common match.

**Why tier A:** Benchmark scripts are in the repository with reproduce commands; hardware (Apple M4), macOS 15.6, rustc 1.99.1, Node 22, LTO, dates and run counts (median of 3 runs of 5 passes) are stated. First-party.

## Use it when

- You show many terminals at once (agent dashboards, multiplexers) and memory is the constraint
- You want one engine shared by a native daemon and the browser

## Skip it when

- You need xterm.js's full addon ecosystem or exact behaviour beyond the listed parity
- You read whole buffers as text often, where xterm.js is 5-26x faster

## How it is fast

Parsing runs in alacritty_terminal compiled to WebAssembly, so the hot loop is not JS. Scrollback is stored compressed as UTF-8 plus attribute runs (about 100 bytes per 120-column line, against 1,440 in xterm.js). The renderer redraws only damaged rows, and all panes share one WebGL2 context and glyph atlas.

## What it costs

- Two wasm modules to download (about 430 KiB gzipped together)
- Compressed history costs 3-50% parse throughput once scrollback is full

## Problems with the evidence

- First-party, on one Apple M4
- Version 0.0.x, labelled experimental
- Generated output; the README notes the fill compresses better than real agent output

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> with 17 panes of 10,000 lines of scrollback, the browser's renderer process grows by less than a third of what it grows by with xterm.js
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Renderer process | +119 MB | +413 MB | | GPU process | +11 MB | +38 MB | | JS heap | 3 MB | 41 MB |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Log lines, some colour | 499 | 318 | 96 | | Truecolor fg and bg in every cell | 743 | 548 | 142 | | Hangul, CJK and emoji | 319 | 252 | 101 |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Scrolling region (DECSTBM) | 503 | 337 | 41 |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Log lines | 148 | 90 | 24 |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Hangul, CJK and emoji | 103 | 93 | 26 |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> | Scrolling region | 168 | 40 | 27 |
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> xterm.js is faster at whole-buffer text a line at a time (5–26×) and at searching for a common match.
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> **Setup.** Apple M4 (4 performance and 6 efficiency cores, 16 GB), macOS 15.6, rustc 1.99.1, 2026-11-03.
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> Node 22 on an Apple M4, 120×40 with 10,000 lines of scrollback, 8 MiB of generated output per row fed in 64 KiB chunks, the median of 3 runs, each the median of 5 passes
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/README.md)

> license = "Apache-2.0"
>
> — [github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36…](https://github.com/openwong2kim/wongtty/blob/d29a4795a9d41abdf4105cd352eb36dc01162eaf/Cargo.toml)

</details>
