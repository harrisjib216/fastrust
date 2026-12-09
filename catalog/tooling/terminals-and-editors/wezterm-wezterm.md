# WezTerm (GPU-accelerated terminal emulator and multiplexer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> GPU-rendered terminal and multiplexer whose keypress latency and output throughput in third-party tests were no better than the platform's own terminals, except legacy conhost and xterm on throughput.

| | |
|---|---|
| **Beats** | The platform's default terminal: GNOME Terminal (VTE) and xterm on Linux, Terminal.app on macOS, conhost.exe and Windows Terminal on Windows |
| **Claimed result** | Claim: a GPU-accelerated cross-platform terminal emulator (no numbers published by the project). Keypress-to-screen latency (lower is better): Chad Austin on Windows 10, median 66.7 ms under WSL1 and 62.5 ms with cmd.exe vs 33.3 for conhost.exe under WSL1; fullscreen Emacs 75 ms vs 45.8 for conhost.exe and 75 for Windows Terminal. Luke Harris on macOS 12.4, 45.8 ms vs 45.4 for Terminal.app. Throughput: Warp's vtebench on macOS (average ms, lower is better), scrolling 687.77 vs 283.34 for Terminal.app, dense_cells 28.15 vs 24.91, unicode 1279.25 vs 34.45; termbench small, manyline 8.9436 s vs 2.6789 and longline 11.4587 vs 1.6473, but fgperchar 0.6487 vs 453.9888 and overall 21.7793 vs 1367.209. kitty's parser benchmark (Ryzen 7 PRO 5850U, Linux/X11), average 48.5 MB/s vs 61.83 for GNOME Terminal, 30.72 for xterm 389 and 27.48 for Konsole. Chad Austin's cat of a 100,000-line file, 6.2 s vs 21.8 for conhost.exe and 5.25 for Windows Terminal. |
| **Workload** | Keypress-to-screen latency measured by camera: Chad Austin with a 240 Hz camera on Windows 10 (February 2024, 80x50 window, empty prompt and fullscreen Emacs) and Luke Harris with Is It Snappy slow-motion video on macOS (July 2022, 90x30 window). Output throughput: Warp's vtebench and termbench runs on macOS with April 2022 builds, kitty's kitten __benchmark__ parser test with rendering suppressed (WezTerm 20230712), and Chad Austin's time cat of a 100,000-line file. |
| **Metric** | latency (ms, lower is better) and output throughput (MB/s, or ms and s per run) |
| **Hardware** | Varies by source: Intel i7-4771 with a GTX 1060 (Chad Austin); 2021 MacBook Pro with M1 Pro (Luke Harris); AMD Ryzen 7 PRO 5850U (kitty); not stated by Warp |
| **OS** | Windows 10 (Chad Austin), macOS 12.4 (Luke Harris) and macOS in Warp's run, Linux/X11 (kitty) |
| **Toolchain** | Release binaries: WezTerm 20220319-142410-0fcdea07 (Warp), 20220624 (Luke Harris), 20230712 (kitty), 20240203-110809-5046fc22 (Chad Austin) |
| **Measured** | 2024-02 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and FreeBSD/NetBSD (X11 and Wayland), macOS, Windows 10 and later |
| **Install** | A release or nightly binary from wezterm.org, or your package manager (brew install --cask wezterm, winget install wez.wezterm, flatpak) |
| **Links** | [repository](https://github.com/wezterm/wezterm) · [documentation](https://wezterm.org/) · [benchmark](https://chadaustin.me/2024/02/windows-terminal-latency/) |

## Verdict

WezTerm makes no numeric speed claim, only that it is GPU-accelerated, and third-party measurements do not show that rendering on the GPU makes it faster than the terminal the platform ships. Keypress latency was on par with Terminal.app on macOS (45.8 ms vs 45.4) and about twice conhost's on Windows (66.7 ms vs 33.3 under WSL1). Throughput was mixed: Warp's vtebench run had it 2.4x slower than Terminal.app on scrolling and 37x slower on unicode output, and kitty's parser benchmark put it 22% below GNOME Terminal; it beat only conhost (3.5x faster on a cat of 100,000 lines, but behind Windows Terminal) and xterm (48.5 vs 30.72 MB/s) (ratios derived from page data).

**Why tier B:** Four measurement sets from people outside the project (Chad Austin's 240 Hz camera timing and cat test, Luke Harris's slow-motion video timing, Warp's vtebench and termbench run, kitty's benchmark kitten), with WezTerm versions stated and hardware stated for three. Two come from competing terminals (Warp and kitty), all are from 2022 to 2024, and none states a build or toolchain.

## Use it when

- You want tabs, splits, a built-in multiplexer with SSH domains, ligatures and Lua configuration in one cross-platform terminal, and speed is not the deciding factor
- Your workload changes colors on almost every character (termbench's fgperchar case), where it was far faster than Terminal.app in Warp's run

## Skip it when

- Keypress latency matters most: conhost and mintty on Windows measured about half its latency, and Terminal.app and kitty matched or beat it on macOS
- Commands produce large amounts of plain output: Terminal.app, Windows Terminal, GNOME Terminal and Alacritty all sank output faster in the published runs

## How it is fast

WezTerm parses terminal output into a cell model and rasterizes glyphs into a texture atlas that the GPU composites, through WebGPU by default since 20240127 (OpenGL before, with a software rasterizer as a fallback). GPU drawing keeps the cost of redrawing a full screen low, but it does not shorten the path from a keypress to the next presented frame, and the parser and the multiplexer layer that every pane goes through are where the measured throughput gaps show up.

## What it costs

- Higher memory use than the platform terminals: 134,000 KiB after startup against 6,500 for conhost in Chad Austin's run
- Needs a working GPU driver for WebGPU or OpenGL; the software front end is a fallback

## Problems with the evidence

- No source is newer than February 2024, and WezTerm has had many nightly builds since its last tagged release
- Two throughput sources are competitors' documentation (Warp's and kitty's), each showing its own product near the top; Warp's run states no hardware
- kitty's benchmark suppresses rendering, so it measures parsing rather than drawing
- Chad Austin measured WezTerm at 85% of a core and 134,000 KiB after startup on Windows and called the CPU use a bug, which may have affected his latency and throughput numbers
- Each source used its own window size, font and settings; numbers are not comparable across sources

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> *A GPU-accelerated cross-platform terminal emulator and multiplexer written by
>
> — [github.com/wezterm/wezterm/blob/c2c5f3edfa21106c9f2a96d7da6bacf5f21…](https://github.com/wezterm/wezterm/blob/c2c5f3edfa21106c9f2a96d7da6bacf5f214f165/README.md)

> OpenGL - use GPU accelerated rasterization
>
> — [wezterm.org/config/lua/config/front_end.html](https://wezterm.org/config/lua/config/front_end.html)

> The default is "WebGpu". In earlier versions it was "OpenGL"
>
> — [wezterm.org/config/lua/config/front_end.html](https://wezterm.org/config/lua/config/front_end.html)

> WezTerm (20240203-110809-5046fc22)
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> Windows 10 Intel i7-4771 @ 3.5 GHz NVIDIA GTX 1060
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> conhost.exe WSL1 33.3 8 MinTTY WSL1 33.3 8 conhost.exe Cygwin 41.3 10 MinTTY Cygwin 57.9 14 WezTerm cmd.exe 62.5 15 Alacritty WSL1 62.5 15 WezTerm WSL1 66.7 16 Windows Terminal WSL1 66.7 16
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> conhost.exe 45.8 11 MinTTY 52.42 12 WezTerm 75 18 Windows Terminal 75 18
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> I generated a 100,000-line file with
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> MinTTY WSL1 0.57 MinTTY Cygwin 2.2 Windows Terminal 5.25 Alacritty 5.75 WezTerm 6.2 conhost.exe 21.8
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> conhost 0% 6,500 Alacritty 5% 74,000 MinTTY WSL1 10% 10,200 MinTTY Cygwin 10% 10,500 Windows Terminal 20% 73,700 WezTerm 85% 134,000
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> The WezTerm CPU usage has to be a bug.
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> Terminal.app 45.4 WezTerm 45.8 alacritty 57.9
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> I'm running macOS 12.4 Monterey on a 2021 MacBook Pro with an M1 Pro CPU and 16GB of RAM.
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> WezTerm 20220624
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> it's fast, scoring just behind kitty and on par with Terminal.app in my tests.
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> Alacritty & WezTerm - both of those terminals are written in Rust and are well-known for their speed and overall performance
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> WezTerm 20220319-142410-0fcdea07
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> dense_cells 43.88 24.91 144.84 7.25 28.15 scrolling 30.06 283.34 1257.57 31.75 687.77
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> unicode 66.47 34.45 93.01 16.78 1279.25
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> manyline 6.7854 2.6789 8.7057 1.2532 8.9436 longline 9.0033 1.6473 9.0849 0.8179 11.4587 fgperchar 1.3716 453.9888 2.6625 0.2788 0.6487
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> overall result 20.0006 1367.209 25.0413 2.943 21.7793
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> Measurements were taken under Linux/X11 with an AMD Ryzen 7 PRO 5850U .
>
> — [sw.kovidgoyal.net/kitty/performance/](https://sw.kovidgoyal.net/kitty/performance/)

> gnometerm 3.50.1 33.4 55.0 16.1 142.8 61.83 alacritty 0.13.1 43.1 46.5 32.5 94.1 54.05 wezterm 20230712 16.4 26.0 11.1 140.5 48.5 xterm 389 47.7 18.3 0.6 56.3 30.72 konsole 23.08.04 25.2 37.7 23.6 23.4 27.48
>
> — [sw.kovidgoyal.net/kitty/performance/](https://sw.kovidgoyal.net/kitty/performance/)

</details>
