# SuperLightTUI (immediate-mode terminal UI library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Terminal UI frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Immediate-mode terminal UI library that rendered matched screens 2.2x to 27x faster per frame than ratatui 0.30.2 in its authors' text-equivalent harness.

| | |
|---|---|
| **Beats** | ratatui 0.30.2 with crossterm 0.29 (Terminal::try_draw into an in-memory CrosstermBackend) |
| **Claimed result** | Median µs per frame, SLT v0.26 vs ratatui 0.30.2: static dashboard 200x60 10.2 vs 106.9 (0.10x); 10k-item list 23.0 vs 622.1 (0.04x); 1000x6 table 55.8 vs 997.5 (0.06x); 60 nested bordered boxes 157.8 vs 340.0 (0.46x); one cell changing 10.2 vs 107.0; idle 10.3 vs 106.8. README summary: ~2.2x on nested boxes and 10-27x on the others |
| **Workload** | Rendering identical visible text per frame into an in-process ANSI sink with persistent front/back buffers (steady-state diffing): a 200x60 dashboard, a 10k-row list at 100x50, a 1000x6 table at 200x60, 60 nested boxes at 240x80, and one-cell-change and idle frames |
| **Metric** | Median time per frame (µs); also allocations and bytes per frame |
| **Hardware** | Apple M3 Pro (aarch64), shared machine with load average ~4-5 |
| **OS** | macOS |
| **Toolchain** | rustc 1.98.0, release profile (debug = 1), superlighttui default features |
| **Measured** | 2026-10-18 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Terminals via crossterm on Linux, macOS and Windows; WebAssembly backend; MSRV 1.88 |
| **Install** | cargo add superlighttui |
| **Links** | [repository](https://github.com/subinium/superlighttui) · [documentation](https://docs.rs/superlighttui) · [benchmark](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md) |

## Verdict

A matched harness with a visible-text equivalence check renders the same screens through both libraries; SLT 0.26 was faster per frame on all six shared workloads, about 2.2x on 60 nested boxes and 10x to 27x on a dashboard, a 10k-item list and a 1000-row table. The authors also retracted an earlier unequal comparison. The SLT arm mirrors its flush path rather than calling the production Terminal, which the harness lists as an open gap.

**Why tier A:** Public harness (bench/ratatui-compare, own Cargo.lock, ratatui pinned) with the commands, machine (Apple M3 Pro, macOS), rustc 1.98.0, profile and date recorded; first-party and on a shared host.

## Use it when

- Your TUI redraws large lists or tables every frame and render time or allocation churn shows up in profiles
- You want an immediate-mode API with built-in focus and mouse handling and a small dependency tree

## Skip it when

- Your screens are small and static: both libraries finish well inside a 16.6 ms frame
- You depend on ratatui's widget ecosystem (third-party widgets, ratatui-based apps)

## How it is fast

A double buffer is diffed cell by cell and only changed spans are written, with rows skipped when nothing in them was written; lists and tables render only visible rows with zero steady-state allocations, where ratatui's List and Table build per-item widget values every frame.

## What it costs

- A younger, smaller ecosystem than ratatui
- Immediate-mode layout uses the previous frame for interaction, a different model from ratatui's

## Problems with the evidence

- The SLT arm mirrors Terminal::flush instead of driving the production Terminal, an open gap the harness lists
- The ratatui arms were adjusted to match SLT's default output (for example its progress bar and table rules), which made ratatui's table case slower than the original prototype
- First-party measurements on a shared host; absolute microseconds are noisy, though the README says the ratios held across runs

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - host: Apple M3 Pro (aarch64-macos), shared machine, load average ~4-5 - rustc: rustc 1.98.0 (88d9e12ae 2026-08-18) - profile: release (`debug = 1`) - superlighttui: default features - ratatui: 0.30.2
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md)

> | Workload | SLT v0.25.0 | SLT base `df6690e` | SLT v0.26 | ratatui 0.30.2 | SLT / ratatui | |---|---|---|---|---|---| | a. static dashboard 200x60 | 213.6 | 13.2 | **10.2** | 106.9 | 0.10x | | b. 10k `ui.list`, 100x50 | 1834.0 | 72.3 | **23.0** | 622.1 | 0.04x | | b'. 10k `ui.virtual_list`, 100x50 | 262.8 | 73.8 | **25.8** | — | — | | c. table 1000x6, 200x60 | 1037.9 | 166.4 | **55.8** | 997.5 ¹ …
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md)

> SLT is faster than ratatui on every workload: ~2.2x on the nested boxes, where every row of the screen is written each frame, and 10-27x on the others.
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md)

> - The SLT arm mirrors `Terminal::flush`; driving the production code needs a   persistent `#[doc(hidden)]` sink `Terminal` in `superlighttui` (the current   `PtyBackend` builds a new `Terminal` per render, so every frame is a full   redraw).
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md)

> The ratatui arm was adjusted to SLT's default output (never the other way, so the SLT arm measures what SLT users get):
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/bench/ratatui-compare/README.md)

> **Why the old figure was wrong.** Earlier versions of this guide compared `dashboard_200x60/slt` (~81 µs) with ratatui 0.29 `Terminal::draw` on ratatui's `TestBackend` (~183 µs) and concluded SLT was "roughly half" ratatui's cost. That comparison was unequal. SLT's `TestBackend::render` runs reset + the frame kernel with **no diff and no flush** (`src/test_utils.rs`), while ratatui's `Terminal::dr…
>
> — [github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4ca…](https://github.com/subinium/superlighttui/blob/9ca4e5a7411893c32a72e998e4cac9fa2486c6ce/docs/internals/performance.md)

</details>
