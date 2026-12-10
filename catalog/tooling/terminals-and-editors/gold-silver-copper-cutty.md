# CuTTY (terminal emulator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> An Alacritty fork with a wgpu/Vello/Parley renderer that beat Alacritty, Kitty and Ghostty in 14 of 15 throughput tests in its author's runs, 1.04x to 1.59x ahead of Alacritty.

| | |
|---|---|
| **Beats** | Alacritty, the GPU terminal CuTTY is forked from (its OpenGL renderer replaced), with Kitty and Ghostty alongside; versions not stated |
| **Claimed result** | vtebench averages, CuTTY vs Alacritty vs Kitty vs Ghostty: dense_cells 8.04 vs 10.23 vs 17.99 vs 9.57 ms; scrolling 112.21 vs 120.73 vs 163.10 vs 115.32 ms; sync_medium_cells 12.45 vs 15.11 vs 45.89 vs 16.36 ms; unicode 7.65 vs 10.60 vs 14.18 vs 9.03 ms. Kitty benchmark: only ASCII 1.88s vs 2.57s vs 2.07s vs 2.58s; images 1.56s vs 2.29s vs 2.04s vs 10.35s; long escape codes 4.82s vs 6.28s vs 2.42s vs 11.02s. CuTTY 'won 4 of 5 kitty benchmark categories and all 10 measured vtebench categories' |
| **Workload** | Terminal throughput: alacritty/vtebench's ten PTY write benchmarks (cell fills, scrolling regions, unicode, synchronized updates) and kitty's own `kitten __benchmark__` (ASCII, Unicode, CSI codes, long escape codes, images), each terminal launched in turn by bench.sh |
| **Metric** | vtebench mean milliseconds per sample; kitty benchmark seconds and MB/s |
| **OS** | macOS (the vtebench comparison script is macOS-specific) |
| **Toolchain** | CuTTY release profile: thin LTO |
| **Measured** | 2026-03-18 |
| **Last commit** | 2026-08-03 |
| **Platforms** | Linux, BSD, macOS, Windows |
| **Install** | cargo install cutty |
| **Links** | [repository](https://github.com/gold-silver-copper/CuTTY) · [documentation](https://docs.rs/cutty) · [benchmark](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md) |

## Verdict

In the author's March 2026 runs CuTTY beat Alacritty in every vtebench and kitty-benchmark test, by 1.04x to 1.39x on vtebench (dense_cells 8.04 vs 10.23 ms, unicode 7.65 vs 10.60 ms, scrolling 112.21 vs 120.73 ms) and by 1.28x to 1.59x in kitty's throughput tests (ASCII 1.88 s vs 2.57 s, Unicode 1.28 s vs 2.04 s; ratios derived from page data). Kitty was about 2x faster than CuTTY on long escape codes (2.42 s vs 4.82 s). These are throughput numbers only; the README says latency and frame consistency were not measured.

**Why tier C:** First-party; a committed bench.sh drives vtebench and kitty's benchmark against all four terminals, but the machine, terminal versions, window size and fonts are not stated (the vtebench runner is macOS-only).

## Use it when

- You like Alacritty's minimal design and want a modern GPU backend (Metal, Vulkan, DX12) instead of OpenGL
- Your workloads are output-heavy (logs, builds, cat of large files) where throughput matters

## Skip it when

- You need tabs, splits or other features Alacritty also leaves to a multiplexer
- Input latency is what you care about: it was not measured
- You want a mature release; the README calls it beta

## How it is fast

It keeps Alacritty's VT parser and grid and replaces the OpenGL renderer and font code with a wgpu/Vello rendering stack and a Parley text pipeline, targeting Metal, Vulkan or DirectX 12; throughput tests reward how quickly the terminal consumes PTY output between frames.

## What it costs

- Fonts are handled differently from Alacritty, so configurations need adjusting
- Depends on wgpu/Vello, a larger graphics stack than Alacritty's OpenGL renderer

## Problems with the evidence

- First-party runs on one unspecified machine; terminal versions, fonts and window size not stated
- vtebench measures throughput only, and its own README warns against broad conclusions
- Kitty was about twice as fast on long escape codes (derived from page data)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> CuTTY is a fork of Alacritty that replaces the old OpenGL renderer with a `wgpu`/`vello` rendering stack and a `parley` text pipeline.
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> On the local runs from March 18, 2026, CuTTY won 4 of 5 kitty benchmark categories and all 10 measured `vtebench` categories.
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | Images | `1.56s @ 342.1 MB/s` | `2.29s @ 233.0 MB/s` | `2.04s @ 261.4 MB/s` | `10.35s @ 51.5 MB/s` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | Long escape codes | `4.82s @ 162.7 MB/s` | `6.28s @ 124.9 MB/s` | `2.42s @ 324.1 MB/s` | `11.02s @ 71.2 MB/s` | Kitty |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | Only ASCII chars | `1.88s @ 106.5 MB/s` | `2.57s @ 77.7 MB/s` | `2.07s @ 96.4 MB/s` | `2.58s @ 77.5 MB/s` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | dense_cells | `8.04ms avg (90% < 8ms)` | `10.23ms avg (90% < 11ms)` | `17.99ms avg (90% < 18ms)` | `9.57ms avg (90% < 10ms)` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | scrolling | `112.21ms avg (90% < 113ms)` | `120.73ms avg (90% < 122ms)` | `163.10ms avg (90% < 183ms)` | `115.32ms avg (90% < 117ms)` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | sync_medium_cells | `12.45ms avg (90% < 13ms)` | `15.11ms avg (90% < 15ms)` | `45.89ms avg (90% < 46ms)` | `16.36ms avg (90% < 17ms)` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> | unicode | `7.65ms avg (90% < 8ms)` | `10.60ms avg (90% < 11ms)` | `14.18ms avg (90% < 9ms)` | `9.03ms avg (90% < 9ms)` | CuTTY |
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> Other aspects like latency or framerate and frame consistency are more difficult to quantify.
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/README.md)

> bash "${SCRIPTS_DIR}/compare-vtebench-macos.sh"
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/bench.sh)

> [profile.release] lto = "thin"
>
> — [github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6…](https://github.com/gold-silver-copper/CuTTY/blob/1849dd250260b3a00b4c0592a6545868aac12527/Cargo.toml)

</details>
