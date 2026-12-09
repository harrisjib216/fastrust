# Microfetch (minimal no_std system-info fetch tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (no_std, with an assembly crate)` · `GPL-3.0` · 🟢 active

> A tiny no_std Linux fetch tool that prints a fixed set of system info in about 0.6 ms, versus about 141 ms for fastfetch doing much more.

| | |
|---|---|
| **Beats** | fastfetch (named as the tool it replaces), plus pfetch, neofetch, nitch and macchina |
| **Claimed result** | 604.4 µs mean vs 140836.6 µs for fastfetch (233.00x), 406309.9 µs for neofetch (672.20x), 13603.7 µs for macchina (22.51x) |
| **Workload** | One invocation of each fetch tool with its default output |
| **Metric** | mean wall time per invocation (hyperfine) |
| **Hardware** | author's desktop (unspecified), under medium system load |
| **OS** | Linux (NixOS) |
| **Toolchain** | hyperfine |
| **Last commit** | 2026-11-07 |
| **Platforms** | Linux |
| **Install** | nix profile add nixpkgs#microfetch, or cargo build from source |
| **Links** | [repository](https://github.com/NotAShelf/microfetch) · [documentation](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md) · [benchmark](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md#benchmarks) |

## Verdict

The hyperfine table puts Microfetch at 604.4 µs mean against 140836.6 µs for fastfetch (233.00x), 406309.9 µs for neofetch (672.20x) and 13603.7 µs for macchina (22.51x). Sub-millisecond startup for a static no_std binary that reads a handful of /proc and /etc files is plausible, but the ratios compare very different amounts of work: Microfetch prints a fixed, short list (hostname, kernel, shell, desktop, memory, root storage, colours) and is customised by patching the source, while fastfetch's default run probes far more hardware and software. The run was on an unnamed 'Desktop system' under 'medium system load', and the README warns the numbers 'will not be always kept up to date'. The speed is real; the 200x+ multiples are not a like-for-like measure of fetch-tool efficiency.

**Why tier C:** First-party hyperfine table; machine not described, run under medium load, undated and possibly stale.

## Use it when

- You run a fetch tool on every shell start and only need hostname, kernel, shell, desktop, memory and root-disk usage

## Skip it when

- You want GPU, CPU model, package counts or configurable output: fastfetch reports far more
- You are not on Linux

## How it is fast

A ~24 kB static no_std binary with no libc that reads only a few kernel and config files and prints a fixed layout, so almost all of its time is process startup.

## What it costs

- Fixed output and scope in exchange for startup speed

## Problems with the evidence

- Unnamed machine under medium system load; the README says the table is not always kept up to date
- Tools do different amounts of work, so the multiples overstate the per-feature difference
- Customisation means patching the source

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | `microfetch` |      604.4 ± 64.2 |    516.0 |   1184.6 |           1.00 |             Yes | | `fastfetch`  | 140836.6 ± 1258.6 | 139204.7 | 143299.4 | 233.00 ± 24.82 |              No |
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

> | `neofetch`   | 406309.9 ± 1810.0 | 402757.3 | 409526.3 | 672.20 ± 71.40 |              No |
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

> | `macchina`   |   13603.7 ± 339.7 |  12642.9 |  14701.4 |   22.51 ± 2.45 |              No |
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

> Below are the actual benchmarks with Hyperfine measured on my Desktop system. The benchmarks were performed under medium system load, and may not be the same on your system. Please _also_ note that those benchmarks will not be always kept up to date
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

> Aims to replace [fastfetch] on my personal system, but [probably not yours](#customizing).
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

> - No dependencies (not even libc!) - Tiny binary (~24kb)
>
> — [github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb476…](https://github.com/NotAShelf/microfetch/blob/b06c987bf6ea9606f203a6304cb4764eca56984a/docs/README.md)

</details>
