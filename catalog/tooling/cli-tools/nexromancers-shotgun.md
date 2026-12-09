# shotgun (X11 screenshot tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> Minimal X11 screenshot tool that took 293 ms per 4K PNG capture against maim's 629 ms (2.15x faster) in its author's hyperfine run.

| | |
|---|---|
| **Beats** | maim (the C++ X11 screenshot utility), version not stated |
| **Claimed result** | 3840x2160 screen, hyperfine 50 runs: shotgun 293.0 ms ± 3.2 ms vs maim 629.3 ms ± 3.7 ms, 2.15 ± 0.03 times faster. With uncompressed PAM output: 116.8 ms ± 2.8 ms vs 294.5 ms ± 3.3 ms for shotgun's own PNG output, 2.52 ± 0.07 times faster. |
| **Workload** | Capture the whole X11 root window at 3840x2160 and write the image to /dev/null |
| **Metric** | wall time per screenshot (hyperfine mean of 50 runs) |
| **OS** | Linux (X11) |
| **Measured** | 2019-10 |
| **Last commit** | 2024-05-23 |
| **Platforms** | X11 on Linux and BSD (no Wayland) |
| **Install** | cargo install shotgun |
| **Links** | [repository](https://github.com/neXromancers/shotgun) · [documentation](https://github.com/neXromancers/shotgun/blob/master/README.md) · [benchmark](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md) |

## Verdict

In a hyperfine run of 50 full-screen 3840x2160 captures piped to /dev/null, shotgun took 293.0 ms against maim's 629.3 ms (2.15x), with tight error bars, which supports the README's 'twice as fast'. The author found shotgun's remaining time is all in PNG encoding, and its -f pam output cut it to 116.8 ms.

**Why tier C:** First-party hyperfine commands and output in the README; no CPU, maim version, rustc version or output-size comparison is given.

## Use it when

- You script frequent X11 screenshots and want lower latency than maim
- You pipe frames into another tool and can take uncompressed PAM output

## Skip it when

- You run Wayland
- You need cursor blending, window-relative geometry or JPEG output built in

## How it is fast

It grabs the root window with a single X GetImage request through x11rb and encodes with the image crate's PNG encoder, and drops maim's cursor blending, XShape handling and most options; the author's profiling put all remaining time in PNG encoding, which the -f pam option skips entirely.

## What it costs

- Only PNG and PAM output and few command-line flags
- X11 only

## Problems with the evidence

- Single 2019 measurement on one 4K screen; no maim version, CPU or output sizes, so part of the gap may be different PNG compression settings
- shotgun does less than maim (no cursor blending, no XShape), so it is not a like-for-like comparison
- The code has since moved to newer x11rb and image versions; the numbers were not re-run

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> I've claimed that shotgun is twice as fast as maim, here's some supporting
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> $ xrandr --fb 3840x2160
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> hyperfine --warmup 15 --min-runs 50
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> Benchmark #1: maim > /dev/null   Time (mean ± σ):     629.3 ms ±   3.7 ms
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> Benchmark #2: shotgun - > /dev/null   Time (mean ± σ):     293.0 ms ±   3.2 ms
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> 2.15 ± 0.03 times faster than 'maim > /dev/null'
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> Further profiling has shown that the bottleneck in shotgun lies fully within the PNG encoder.
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> Benchmark #1: shotgun -f png - > /dev/null   Time (mean ± σ):     294.5 ms ±   3.3 ms
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> Benchmark #2: shotgun -f pam - > /dev/null   Time (mean ± σ):     116.8 ms ±   2.8 ms
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> 2.52 ± 0.07 times faster than 'shotgun -f png - > /dev/null'
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

> - No cursor blending
>
> — [github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f…](https://github.com/neXromancers/shotgun/blob/f9b00a3e7da35e31025a847b3ae83f29fdb3d039/README.md)

</details>
