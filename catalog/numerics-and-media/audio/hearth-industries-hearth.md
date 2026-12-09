# Hearth (Discord audio streaming server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust alternative to the Java LavaLink audio server for Discord bots, claimed to use 30x less memory but slightly more CPU, with no figures published.

| | |
|---|---|
| **Beats** | LavaLink, the Java audio-streaming server used by Discord music bots |
| **Claimed result** | 30X less memory than LavaLink; slightly worse CPU usage than LavaLink (DigitalOcean droplet, 4 Intel CPU cores, 4GB of memory) |
| **Workload** | Streaming audio to Discord voice channels for music bots (details not published) |
| **Metric** | resident memory (ps) and CPU usage (top) |
| **Hardware** | DigitalOcean droplet, 4 Intel CPU cores, 4 GB RAM |
| **OS** | Linux |
| **Last commit** | 2024-10-08 |
| **Platforms** | Linux on x86 or non-Apple ARM; the README says it fails silently on Apple Silicon |
| **Install** | Build from source (cargo build --release) and run with a config.toml |
| **Links** | [repository](https://github.com/Hearth-Industries/Hearth) · [benchmark](https://github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd61228e1eaaf1b3/README.md) |

## Verdict

The README claims 30x less memory than LavaLink but gives no measured values, workload or LavaLink version, and concedes Hearth used slightly more CPU. Its 2023 Hacker News launch title said "30X faster", which the README's own benchmark does not support: the only measured advantage is memory, observed with ps on one droplet.

**Why tier D:** A single directional ratio from the authors, read off top and ps, with no figures, workload or harness published.

## Use it when

- Memory-constrained hosts running Discord music bots where LavaLink's JVM footprint is the problem

## Skip it when

- CPU is the constraint: the authors report slightly worse CPU usage than LavaLink
- You need LavaLink's plugin ecosystem, sources or Apple Silicon support

## How it is fast

A native Rust process without a JVM heap, so resident memory stays small; audio handling goes through a Rust Discord voice client.

## What it costs

- Higher CPU usage than LavaLink, per the authors

## Problems with the evidence

- No absolute memory or CPU numbers, LavaLink version or workload are given
- The launch headline's "30X faster" refers to memory, not speed
- Stale since 2024

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Hearth is a LavaLink Alternative written in Rust. That uses 30X less memory, and is almost in a state of feature parity.
>
> — [github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd…](https://github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd61228e1eaaf1b3/README.md)

> Hearth uses 30X less Memory than LavaLink, unfortunately Hearth has slightly worse CPU usage than LavaLink, due to inefficiencies in the client library Hearth uses to interact with Discord.
>
> — [github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd…](https://github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd61228e1eaaf1b3/README.md)

> These numbers where derived by running Hearth in a DigitalOcean Droplet with 4 Intel CPU cores and 4GB of Memory. And observing CPU usage with `top` and memory usage with `ps`
>
> — [github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd…](https://github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd61228e1eaaf1b3/README.md)

> Note: Hearth does not support usage on Apple Silicon/ Hearth will fail silently if used on Apple Silicon.
>
> — [github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd…](https://github.com/Hearth-Industries/Hearth/blob/8c76d96bafd1ac204ca742a6cd61228e1eaaf1b3/README.md)

> Hearth: An audio streaming server 30X Faster than LavaLink
>
> — [news.ycombinator.com/item?id=36222092](https://news.ycombinator.com/item?id=36222092)

</details>
