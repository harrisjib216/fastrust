# rgl (Minecraft Bedrock add-on compiler, Regolith-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Regolith-compatible Bedrock add-on compiler that built Mojang's sample project 8x faster than Regolith (4.2x vs its unsafe fast mode).

| | |
|---|---|
| **Beats** | Regolith, the standard Bedrock add-on compiler (default run and with --unsafe --symlink-export) |
| **Claimed result** | rgl run 44.6 ms vs regolith run 356.6 ms (8.0x faster) and 185.9 ms with --unsafe --symlink-export (4.2x) |
| **Workload** | Compile Mojang's bedrock-samples project from a clean state |
| **Metric** | mean wall time and peak memory over 10 runs (hyperfine, 2 warmups) |
| **Toolchain** | hyperfine --warmup 2 --runs 10 --setup 'rgl clean' |
| **Last commit** | 2026-11-17 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | curl -fsSL rgl.ink0rr.dev/install.sh \| sh (or the PowerShell installer); also in nixpkgs |
| **Links** | [repository](https://github.com/ink0rr/rgl) · [documentation](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md) · [benchmark](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md#benchmark) |

## Verdict

A hyperfine run on Mojang's bedrock-samples repo, with 'rgl clean' as setup and 10 runs each, gives regolith run 356.6 ms, regolith run --unsafe --symlink-export 185.9 ms and rgl run 44.6 ms: 8.0x faster than default Regolith and 4.2x faster than its fast mode, with about half the memory (25.7 vs 49.2 MiB). The gap holds even against Regolith's unsafe symlink mode, so it is not only Regolith's copy-the-project step. It is one project on an unnamed machine; the README itself says results depend on project size and which filters are used, and filters (external programs) would dominate on real packs.

**Why tier C:** First-party; command line and public sample project given, but machine and OS not stated and only one project measured.

## Use it when

- You build Minecraft Bedrock add-ons with a Regolith project layout and rebuild often

## Skip it when

- Your build time is dominated by slow filters (external scripts), which rgl does not speed up

## How it is fast

Copies and exports the project directories in parallel with rayon (one task per directory entry) and can run independent filters concurrently; the README does not break down where Regolith spends its time.

## What it costs

- Independent reimplementation; check filter compatibility with your Regolith config

## Problems with the evidence

- One sample project, unnamed machine
- Speed depends on project size and filters, as the README notes

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmark result on the [bedrock-samples](https://github.com/Mojang/bedrock-samples) repo.
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md)

> Benchmark 1: regolith run (10 runs)                 mean     ±       σ          min     …     max   Wall Time    356.6 ms  ±    23.9 ms     323.3 ms  …   395.6 ms   Memory        49.2 MiB ±     1.9 MiB     46.8 MiB …    52.0 MiB
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md)

> Wall Time    185.9 ms  ±    16.8 ms     160.8 ms  …   209.2 ms           -47.9%  (1.9x faster)
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md)

> Wall Time     44.6 ms  ±     4.9 ms      37.8 ms  …    51.5 ms           -87.5%  (8.0x faster)   Memory        25.7 MiB ±     0.2 MiB     25.2 MiB …    25.9 MiB          -47.8%  (1.9x less)
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md)

> Results may vary depending on your machine, project size, and what kind of filters are used. In this case, rgl is 8x faster than Regolith and 4.2x faster than Regolith with `--unsafe --symlink-export`.
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/README.md)

> fs::read_dir(from)?         .par_bridge()
>
> — [github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f…](https://github.com/ink0rr/rgl/blob/2576836d67a5151ee1bc89b40ac982ef63a05d3f/src/fs.rs)

</details>
