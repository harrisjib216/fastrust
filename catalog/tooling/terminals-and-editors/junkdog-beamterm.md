# beamterm (terminal-emulator example)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> GPU terminal renderer for WebGL2 and OpenGL 3.3 whose example terminal beats alacritty and Konsole on cell-update and throughput tests but loses on scrolling and unicode.

| | |
|---|---|
| **Beats** | Konsole (the test desktop's default terminal), alacritty, kitty and urxvt |
| **Claimed result** | vtebench at 160x45 (lower is better): dense_cells 13.49 ms vs alacritty 18.5, kitty 33.26, Konsole 64.86; scrolling 172.76 ms vs alacritty 115.16 and Konsole 151.42; unicode 293.74 ms vs alacritty 4.03 and Konsole 39.87. kitten throughput: ASCII 217.9 MB/s vs alacritty 157.3 and Konsole 55.5; long escape codes 584.2 vs 182.4 (alacritty); images 469.8 vs alacritty 518.9 MB/s |
| **Workload** | vtebench rendering tests and kitty's kitten throughput benchmark in a 160x45 terminal on KDE Plasma (Wayland) |
| **Metric** | vtebench time (ms) and kitten throughput (MB/s) |
| **Hardware** | AMD Ryzen AI MAX+ PRO 395 with integrated Radeon 8060S (Strix Halo) |
| **OS** | Arch Linux, kernel 6.17.9, KDE Plasma (Wayland) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-04-01 |
| **Platforms** | WebGL2 (wasm, in the browser) and native OpenGL 3.3 |
| **Install** | cargo add beamterm-renderer |
| **Links** | [repository](https://github.com/junkdog/beamterm) · [documentation](https://docs.rs/beamterm-renderer) · [benchmark](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md) |

## Verdict

The README says the example terminal 'outperforms several established emulators in rendering throughput', and it does lead on cell-update vtebench tests and most kitten throughput tests. But in the same tables it is 1.4x to 2.8x slower than alacritty on every scrolling test, and its unicode test took 293.74 ms against 4.03 ms for alacritty and 39.87 ms for Konsole.

**Why tier C:** First-party runs of public tools (vtebench, kitty's kitten benchmark) with the CPU, GPU, OS, desktop and terminal size stated; no toolchain or per-test methodology.

## Use it when

- You render a terminal grid in the browser (WebGL2) or in an OpenGL app, for example as Ratzilla's backend
- Your workload is dense cell updates, as in TUI dashboards

## Skip it when

- You want a daily-driver terminal: the example is a demo built on vt100 and portable-pty, not a full emulator
- Your output is scroll-heavy or unicode-heavy, where alacritty was 1.4x to 73x faster

## How it is fast

The whole terminal grid is drawn in one instanced draw call from a GPU texture-array glyph atlas, so a full refresh is a single buffer upload rather than per-cell draws.

## What it costs

- HiDPI uses snapped scale factors with the static atlas (the dynamic atlas re-rasterizes)

## Problems with the evidence

- First-party; the benchmarked program is the repository's example terminal, not a released emulator
- One machine with an integrated GPU; results for discrete GPUs or other compositors are not given

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> that outperforms several established emulators in rendering throughput)
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/README.md)

> | CPU       | AMD Ryzen AI MAX+ PRO 395 w/ Radeon 8060S |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | OS        | Arch Linux, kernel 6.17.9                 |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | Desktop   | KDE Plasma (Wayland)                      |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | Terminal  | 160x45                                    |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> Lower is better for vtebench (ms), higher is better for kitten (MB/s).
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | dense_cells                   | **13.49ms** | 18.5ms       | 33.26ms  | 1469.88ms | 64.86ms  |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | scrolling                     | 172.76ms    | **115.16ms** | 168.14ms | 120.7ms   | 151.42ms |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | unicode                       | 293.74ms    | **4.03ms**   | 580.39ms | 15533ms   | 39.87ms  |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | Only ASCII chars         | **217.9 MB/s** | 157.3 MB/s     | 123.3 MB/s | 158.2 MB/s | 55.5 MB/s |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | Long escape codes        | **584.2 MB/s** | 182.4 MB/s     | 332.5 MB/s | 92.4 MB/s  | 82.3 MB/s |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> | Images                   | 469.8 MB/s     | **518.9 MB/s** | 316.9 MB/s | 200.9 MB/s | 37.4 MB/s |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> Terminal emulation is handled by `vt100` and `portable-pty`; beamterm provides the GPU rendering layer.
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/examples/terminal-emulator/README.md)

> - **Single Draw Call** - Renders entire terminal (e.g., 200×80 cells) in one instanced draw
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/README.md)

> | **HiDPI scaling** | Snapped (0.5×, 1×, 2×, 3×...)          | Re-rasterizes at exact DPR                      |
>
> — [github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d…](https://github.com/junkdog/beamterm/blob/7cde6496f2fefcd066d468b810534b307d51234e/README.md)

</details>
