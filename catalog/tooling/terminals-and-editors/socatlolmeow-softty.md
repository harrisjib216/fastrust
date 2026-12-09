# softty (minimal software-rendered Wayland terminal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Tiny CPU-rendered Wayland terminal that starts and exits in 13 ms against 79 ms for foot, measured on startup only.

| | |
|---|---|
| **Beats** | foot, the lightweight native Wayland terminal |
| **Claimed result** | foot true: Wall Time 79.0 ± 7.0 ms, Memory 31.6 MiB; softty -e true: 13.1 ± 1.1 ms (6.0x faster), 9.3 MiB (3.4x less). |
| **Workload** | Launching the terminal to run true and exit |
| **Metric** | wall time (ms) and peak memory (MiB), 40 and 183 runs |
| **OS** | Linux (Wayland) |
| **Last commit** | 2026-10-14 |
| **Platforms** | Linux, Wayland only |
| **Install** | yay -S softty-git, or cargo build --release |
| **Links** | [repository](https://github.com/socatlolmeow/softty) · [documentation](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md) · [benchmark](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md) |

## Verdict

softty -e true started in 13.1 ms against 79.0 ms for foot true (6.0x) and used 9.3 MiB against 31.6 MiB, but that is startup-and-exit of a 0.1.0 terminal with about 2,700 lines of code and a minimal feature set against a full-featured one; no throughput, latency or rendering numbers are given, and the machine, compositor and foot configuration are not stated.

**Why tier C:** First-party; tool output with run counts, means and spreads, but no hardware, versions or harness command.

## Use it when

- You spawn many short-lived terminal windows (scratchpads, launchers) on Wayland and want minimal startup and memory

## Skip it when

- You need a mature terminal's features (scrollback search, sixel, ligatures, server mode); foot's server mode also removes most of its startup cost

## How it is fast

Software rendering into shared-memory buffers with ab_glyph, no GPU/OpenGL context and few dependencies, so there is little to initialize at startup.

## What it costs

- Wayland only, minimal feature set

## Problems with the evidence

- Startup only; no output throughput or input latency measured
- Hardware, compositor and foot configuration not stated
- Version 0.1.0

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Startup time and memory usage, compared against [foot](https://codeberg.org/dnkl/foot):
>
> — [github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c…](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md)

> Benchmark 1: foot true (40 runs)                    mean ±     σ    min …   max   Wall Time [ms]   79.0 ±   7.0   74.3 … 108.6   Memory [MiB]     31.6 ±   0.1   31.4 …  31.8
>
> — [github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c…](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md)

> Benchmark 2: softty -e true (183 runs)                    mean ±     σ    min …   max   Wall Time [ms]   13.1 ±   1.1   11.9 …  17.1   -83.4%  (6.0x faster)   Memory [MiB]      9.3 ±   0.1    9.0 …   9.4   -70.7%  (3.4x less)
>
> — [github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c…](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md)

> - Software rendering with shared-memory buffers, no GPU or OpenGL required
>
> — [github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c…](https://github.com/socatlolmeow/softty/blob/4873e6e964e19139da5260e1451dc9c23dafeb12/README.md)

</details>
