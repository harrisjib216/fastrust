# Alacritty (GPU-rendered terminal emulator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> OpenGL terminal emulator that sinks output several times faster than most default terminals, but in independent tests its keypress latency was no better than xterm, Terminal.app or conhost.

| | |
|---|---|
| **Beats** | The platform's default terminal: xterm and GNOME Terminal (VTE) on Linux, Terminal.app on macOS, conhost.exe and Windows Terminal on Windows |
| **Claimed result** | Claim: Alacritty is the fastest terminal emulator in existence; in the terminals benchmarked with vtebench it is either faster or way faster than the others. Keypress-to-screen latency (lower is better): anarcat, Typometer on Debian 9 with i3, mean 15.1 ms vs 1.7 for uxterm and 27.1 for GNOME Terminal; Dan Luu on macOS, median 31 ms idle vs 6 for Terminal.app; Chad Austin on Windows 10, median 62.5 ms vs 33.3 for conhost.exe (fullscreen Emacs 87.5 vs 45.8); Luke Harris on macOS, 57.9 ms vs 45.4 for Terminal.app. Throughput: Dan Luu 39 MB/s vs 20 for Terminal.app; Warp's macOS vtebench run, scrolling 31.75 ms vs 283.34 for Terminal.app and dense_cells 7.25 vs 24.91, termbench small total 2.943 s vs 1367.209; kitty's parser benchmark (Ryzen 7 PRO 5850U, Linux/X11) average 54.05 MB/s vs 61.83 for GNOME Terminal, 30.72 for xterm 389 and 134.55 for kitty; Chad Austin's cat of a 100,000-line file 5.75 s vs 5.25 for Windows Terminal and 21.8 for conhost.exe. |
| **Workload** | Keypress-to-screen latency measured by software (Typometer: anarcat, May 2018, X11 with i3) or by camera (Dan Luu's internal capture on a 2014 MacBook Pro, 2017; Luke Harris with Is It Snappy slow-motion video on an M1 Pro, July 2022; Chad Austin on Windows 10, February 2024), and output throughput: cat of large files (Dan Luu, Chad Austin), vtebench and termbench (Warp's docs, April 2022 builds), and kitty's kitten __benchmark__ parser test with rendering suppressed (kitty docs, Alacritty 0.13.1). Ivan Molodetskikh's 2024 hardware latency tester appears only as plots. |
| **Metric** | latency (ms, lower is better) and output throughput (MB/s or seconds) |
| **Hardware** | Varies by source: dual-core 2.6 GHz Mid-2014 MacBook Pro (Dan Luu); Intel i7-4771 with a GTX 1060 (Chad Austin); M1 Pro MacBook Pro (Luke Harris); AMD Ryzen 7 PRO 5850U (kitty); not stated by anarcat or Warp |
| **OS** | Linux (Debian 9 with i3 for anarcat, X11 for kitty), macOS 10.12, 12.4 and the Warp run, Windows 10 |
| **Toolchain** | Release binaries: Alacritty 0.10.1 (Warp, Luke Harris), 0.13.1 (Chad Austin, kitty); versions in 2017 and 2018 runs not stated |
| **Measured** | 2018-05-04 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and BSD (X11 and Wayland), macOS, Windows |
| **Install** | cargo install alacritty, a release binary, or your package manager (apt install alacritty, brew install --cask alacritty) |
| **Links** | [repository](https://github.com/alacritty/alacritty) · [documentation](https://alacritty.org/) · [benchmark](https://anarc.at/blog/2018-05-04-terminal-emulators-2/) |

## Verdict

Until December 2020 the README called Alacritty the fastest terminal emulator in existence. Independent measurements back it on throughput against the defaults, with exceptions: it sank output several times faster than Terminal.app and conhost in every published run and beat xterm on average, but Windows Terminal edged it in Chad Austin's cat test and GNOME Terminal averaged higher in kitty's parser benchmark. They do not back it on keypress latency, the measure users feel: anarcat found it at 15.1 ms against 1.7 ms for xterm, Dan Luu at 31 ms against 6 ms for Terminal.app, and Chad Austin at 62.5 ms against 33.3 ms for conhost. The project dropped the claim in 2020 and now calls Alacritty just fast.

**Why tier B:** Six measurement sets from people outside the project, most with tool, hardware and versions stated (Typometer, Is It Snappy camera timing, vtebench, termbench, kitty's benchmark kitten). Two come from competing terminals (kitty and Warp), several are from 2017 to 2022 with old Alacritty versions, and none states a build or toolchain.

## Use it when

- Commands dump large amounts of output and you want the terminal to keep up (logs, builds, cat of big files)
- You want a minimal, configurable terminal and already use tmux or a tiling window manager for tabs and splits

## Skip it when

- Input latency is what you care about: xterm and mlterm on X11, Terminal.app on macOS and conhost on Windows measured lower
- You need tabs, splits or scrollback search built in without a multiplexer; running tmux inside it cut its throughput by half or more in kitty's and Dan Luu's runs

## How it is fast

Alacritty parses the PTY stream with the vte crate's table-driven state machine on its own thread and draws the grid with OpenGL, batching glyphs from a glyph atlas into a few draw calls per frame, so large bursts of output cost little CPU per line. It renders once per frame rather than once per write, which raises throughput but does nothing for the time from a keypress to the next frame.

## What it costs

- No tabs or splits by design; the docs point to tmux or the window manager
- Uses more memory than xterm or st at rest (30 MB vs about 12 MB in anarcat's run)
- Needs OpenGL; software rendering on machines without a working GPU driver is slow

## Problems with the evidence

- The latency comparisons are old for Alacritty's side: anarcat's run predates the threaded renderer he mentions, and Dan Luu's 2017 test ran a version without scrollback; Alacritty is now 0.17
- The GNOME 46 measurements (April 2024, hardware latency tester) show VTE terminals reaching Alacritty's latency, but the numbers are only in plots
- Two throughput sources are competitors' documentation (kitty's and Warp's), each showing its own product near the top; Warp's run states no hardware
- kitty's benchmark suppresses rendering, so it measures parsing; Dan Luu and Chad Austin note mintty and Terminal.app may drop frames to look fast under bulk output
- Each source used its own window size, font and settings; numbers are not comparable across sources

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-08</summary>

> Alacritty is the fastest terminal emulator in existence. Using the GPU for rendering enables optimizations that simply aren't possible without it.
>
> — [github.com/alacritty/alacritty/blob/3a54ce899e48de45dc90de2aaa742f0…](https://github.com/alacritty/alacritty/blob/3a54ce899e48de45dc90de2aaa742f06b003dab4/README.md)

> In the terminals we've [benchmarked](http://github.com/alacritty/vtebench), Alacritty is either faster or **way** faster than the others.
>
> — [github.com/alacritty/alacritty/blob/3a54ce899e48de45dc90de2aaa742f0…](https://github.com/alacritty/alacritty/blob/3a54ce899e48de45dc90de2aaa742f06b003dab4/README.md)

> <h1 align="center">Alacritty - A fast, cross-platform, OpenGL terminal emulator</h1>
>
> — [github.com/alacritty/alacritty/blob/966f93a352aefc06ab26de9f34a5e85…](https://github.com/alacritty/alacritty/blob/966f93a352aefc06ab26de9f34a5e85ab0e77a8a/README.md)

> Program mean std min 90% max uxterm 1.7 0.3 0.7 2 2.4
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> Alacritty 15.1 1.2 12.8 15.9 26.3
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> GNOME Terminal 27.1 1 25.9 27.5 39.3
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> In particular, Alacritty doesn't seem to live up to his "fastest terminal emulator in existence" claims either, although results have improved since I first tested the program in July 2017.
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> The graph above is from a clean Debian 9 (stretch) profile with the i3 window manager .
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> Here we can see rxvt and st are ahead of all others, closely followed by the much newer Alacritty, expressly designed for speed.
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> Another notable result is Alacritty, which takes a surprising amount of memory at 30MB.
>
> — [anarc.at/blog/2018-05-04-terminal-emulators-2/](https://anarc.at/blog/2018-05-04-terminal-emulators-2/)

> alacritty 39 31 28 36 56 18 ok terminal.app 20 6 13 25 30 45 ok
>
> — [danluu.com/term-latency/](https://danluu.com/term-latency/)

> All tests were done on a dual core 2.6GHz 13” Mid-2014 Macbook pro.
>
> — [danluu.com/term-latency/](https://danluu.com/term-latency/)

> Alacritty was tested with tmux because alacritty doesn’t support scrolling back up
>
> — [danluu.com/term-latency/](https://danluu.com/term-latency/)

> conhost.exe WSL1 33.3 8 MinTTY WSL1 33.3 8 conhost.exe Cygwin 41.3 10 MinTTY Cygwin 57.9 14 WezTerm cmd.exe 62.5 15 Alacritty WSL1 62.5 15
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> conhost.exe 45.8 11 MinTTY 52.42 12 WezTerm 75 18 Windows Terminal 75 18 Alacritty 87.5 21
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> I generated a 100,000-line file with
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> MinTTY WSL1 0.57 MinTTY Cygwin 2.2 Windows Terminal 5.25 Alacritty 5.75 WezTerm 6.2 conhost.exe 21.8
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> Windows 10 Intel i7-4771 @ 3.5 GHz NVIDIA GTX 1060
>
> — [chadaustin.me/2024/02/windows-terminal-latency/](https://chadaustin.me/2024/02/windows-terminal-latency/)

> Terminal.app 45.4 WezTerm 45.8 alacritty 57.9
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> I used Is It Snappy? (IIS) for iOS to take slow-motion videos of the screen while pressing keys on my keyboard.
>
> — [dev.to/lkhrs/measuring-terminal-latency-26m7](https://dev.to/lkhrs/measuring-terminal-latency-26m7)

> Measurements were taken under Linux/X11 with an AMD Ryzen 7 PRO 5850U .
>
> — [sw.kovidgoyal.net/kitty/performance/](https://sw.kovidgoyal.net/kitty/performance/)

> kitty 0.33 121.8 105.0 59.8 251.6 134.55 gnometerm 3.50.1 33.4 55.0 16.1 142.8 61.83 alacritty 0.13.1 43.1 46.5 32.5 94.1 54.05
>
> — [sw.kovidgoyal.net/kitty/performance/](https://sw.kovidgoyal.net/kitty/performance/)

> xterm 389 47.7 18.3 0.6 56.3 30.72
>
> — [sw.kovidgoyal.net/kitty/performance/](https://sw.kovidgoyal.net/kitty/performance/)

> dense_cells 43.88 24.91 144.84 7.25 28.15 scrolling 30.06 283.34 1257.57 31.75 687.77
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> overall result 20.0006 1367.209 25.0413 2.943 21.7793
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> Alacritty alacritty 0.10.1 (2844606)
>
> — [docs.warp.dev/terminal/comparisons/performance](https://docs.warp.dev/terminal/comparisons/performance)

> they went from quite bad to pretty much on par with Alacritty, even the GTK 3 GNOME Terminal is very close.
>
> — [bxt.rs/blog/just-how-much-faster-are-the-gnome-46-terminals/](https://bxt.rs/blog/just-how-much-faster-are-the-gnome-46-terminals/)

</details>
