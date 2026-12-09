# switcheroo-control-rs (hybrid-graphics daemon and switcherooctl CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Rust port of switcheroo-control: the switcherooctl CLI lists GPUs about 25x faster than the Python original; the daemon matches the C one.

| | |
|---|---|
| **Beats** | switcheroo-control from freedesktop.org: its Python switcherooctl CLI and C daemon |
| **Claimed result** | switcherooctl list: 5.6 ms vs Python CLI 138.9 ms (24.62 ± 7.74 times faster); launch glxinfo: 146.0 ms vs 262.3 ms (1.80 ± 0.27 times); against the original daemon 26.01 and 1.90 times; CLI peak RSS 6024 kB vs 31740 kB |
| **Workload** | Run switcherooctl list and switcherooctl launch glxinfo -B against the Rust daemon and the original C daemon, Rust CLI against the Python CLI. |
| **Metric** | wall time per command (hyperfine mean); max RSS |
| **OS** | Linux |
| **Toolchain** | release build |
| **Measured** | 2026 |
| **Last commit** | 2026-09-18 |
| **Platforms** | Linux (D-Bus, udev) |
| **Install** | cargo install switcherooctl switcheroo-daemon |
| **Links** | [repository](https://github.com/lumarans30/switcheroo-control-rs) · [documentation](https://crates.io/crates/switcherooctl) · [benchmark](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md) |

## Verdict

The Rust switcherooctl lists GPUs in 5.6-5.9 ms against 139-154 ms for the Python CLI (about 25x) and launches glxinfo 1.8-1.9x faster, against either daemon; the gain is interpreter start-up. The Rust daemon is, as the README says, roughly the same as the C daemon.

**Why tier C:** First-party hyperfine output in the README with commands shown, but no hardware, OS or toolchain stated.

## Use it when

- Scripts or launchers that call switcherooctl often

## Skip it when

- You only need the daemon: it performs like the C original

## How it is fast

A compiled CLI talking to the same net.hadess.SwitcherooControl D-Bus interface through zbus, avoiding the Python interpreter's start-up on every call.

## Problems with the evidence

- Gain is CLI start-up; the launched program dominates for real workloads
- No hardware stated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> The Rust CLI shows significant performance gains over the Python CLI by eliminating the interpreter startup overhead.
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> The Rust daemon has roughly the same performance and memory footprint as the original C daemon.
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Time (mean ± σ):     138.9 ms ±  34.0 ms
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Time (mean ± σ):       5.6 ms ±   1.1 ms
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> 24.62 ± 7.74 times faster than switcherooctl list
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Time (mean ± σ):     262.3 ms ±  31.8 ms
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Time (mean ± σ):     146.0 ms ±  12.6 ms
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> 1.80 ± 0.27 times faster than switcherooctl launch glxinfo -B
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> 26.01 ± 9.07 times faster than switcherooctl list
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> 1.90 ± 0.33 times faster than switcherooctl launch glxinfo -B
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Maximum resident set size (kbytes): 6024
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

> Maximum resident set size (kbytes): 31740
>
> — [github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e…](https://github.com/LuMarans30/switcheroo-control-rs/blob/ac1670a93aae0dcf1e48b62c03c6b53e47939319/README.md)

</details>
