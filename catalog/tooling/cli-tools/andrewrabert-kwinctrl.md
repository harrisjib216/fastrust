# kwinctrl (run-or-raise for KDE Plasma)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of KDE's ww-run-raise that focuses, minimizes or launches a window through KWin's D-Bus scripting API; 10.8 ms vs 21.4 ms per toggle, about 2x faster.

| | |
|---|---|
| **Beats** | ww-run-raise (ww), the shell-script run-or-raise tool for KDE Plasma that kwinctrl rewrites |
| **Claimed result** | hyperfine, 10 runs, toggle-raise a com.mitchellh.ghostty window: kwinctrl 10.8 ms ± 1.6 ms vs ww 21.4 ms ± 1.6 ms, '1.99 ± 0.33 times faster than ww'. |
| **Workload** | Toggling (raising or minimizing) an already running Ghostty terminal window through KWin from a command, as bound to a hotkey |
| **Metric** | wall time per invocation (ms, hyperfine mean) |
| **OS** | Linux with KDE Plasma (version not stated) |
| **Toolchain** | cargo build --release (lto = true, codegen-units = 1); rustc version not stated |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, KDE Plasma 5.x and 6.x on X11 or Wayland |
| **Install** | cargo install --path . from a clone |
| **Links** | [repository](https://github.com/andrewrabert/kwinctrl) · [documentation](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md) · [benchmark](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md) |

## Verdict

In the README's hyperfine run, toggle-raising a Ghostty window took 10.8 ms with kwinctrl against 21.4 ms with ww, '1.99 ± 0.33 times faster', with far less user CPU (1.1 ms vs 8.3 ms); the absolute saving is about 10 ms per keypress.

**Why tier C:** First-party; benchmark.sh is in the repository and the hyperfine output is shown, but 10 runs on an unstated machine, with no KDE, ww or toolchain versions.

## Use it when

- You bind run-or-raise to hotkeys on KDE Plasma and want the switch to feel instant

## Skip it when

- You are not on KDE Plasma, or a 10 ms difference per keypress does not matter to you

## How it is fast

One compiled process talks to KWin's D-Bus scripting interface directly through zbus; ww is a shell script, so each invocation pays for the shell and the external commands it runs (8.3 ms of user CPU against 1.1 ms).

## What it costs

- Must be compiled with a Rust toolchain; ww is a script that runs as is

## Problems with the evidence

- One window class, 10 runs, unstated hardware and Plasma version
- The saving is about 10 ms per invocation

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Toggle-raise a `com.mitchellh.ghostty` window, 10 runs each, via `./benchmark.sh`:
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md)

> Benchmark 1: kwinctrl   Time (mean ± σ):      10.8 ms ±   1.6 ms    [User: 1.1 ms, System: 5.3 ms]
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md)

> Benchmark 2: ww   Time (mean ± σ):      21.4 ms ±   1.6 ms    [User: 8.3 ms, System: 10.6 ms]
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md)

> 1.99 ± 0.33 times faster than ww
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md)

> A Rust rewrite of [ww-run-raise](https://github.com/academo/ww-run-raise), compatible with KDE 5.x and 6.x.
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/README.md)

> //! KWin's D-Bus scripting interface.
>
> — [github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af31335…](https://github.com/andrewrabert/kwinctrl/blob/884b48807b9595ee09b185af3133560b6a1e8bfe/src/kwin.rs)

</details>
