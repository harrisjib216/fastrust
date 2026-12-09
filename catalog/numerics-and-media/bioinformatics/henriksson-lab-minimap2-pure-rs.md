# minimap2-pure-rs (LLM-assisted line-by-line Rust translation of minimap2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Faithful Rust translation of minimap2 with byte-identical output; 1.06x to 1.22x faster than C minimap2 in single runs on four HG002 cases.

| | |
|---|---|
| **Beats** | C minimap2 v2.31 (commit 3c28777), same presets and -t 30 |
| **Claimed result** | Wall time, C vs Rust: HiFi 10k 55.63 s vs 46.51 s (1.196x), ONT 10k 58.67 s vs 48.12 s (1.219x), WGS 1M pairs 58.70 s vs 52.48 s (1.119x), Hi-C 1M pairs 65.99 s vs 62.37 s (1.058x); mean 1.15x |
| **Workload** | Mapping 10k HiFi and ONT reads and 1M WGS and Hi-C read pairs from HG002 (Zenodo 19703025) to a prebuilt hg38 index, PAF output with -c, run serially |
| **Metric** | wall time and peak RSS (single run, /usr/bin/time -v) |
| **OS** | Linux |
| **Measured** | 2026-07-14 |
| **Last commit** | 2026-08-15 |
| **Platforms** | Any Rust target, including WebAssembly |
| **Install** | git clone https://github.com/henriksson-lab/minimap2-pure-rs && cd minimap2-pure-rs && cargo install --path . (library: cargo add minimap2-pure-rs) |
| **Links** | [repository](https://github.com/henriksson-lab/minimap2-pure-rs) · [documentation](https://docs.rs/minimap2-pure-rs) · [benchmark](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md) |

## Verdict

On public HG002 reads mapped to hg38 with 30 threads, the translation produced byte-identical PAF and was 1.058x to 1.219x faster in wall time (55.63 s vs 46.51 s on 10k HiFi reads, 65.99 s vs 62.37 s on 1M Hi-C pairs), mean 1.15x, with similar memory. Each case was timed once, the runs are short enough that loading the prebuilt hg38 index is a large share of each, and the authors themselves advise most users to stay with the original.

**Why tier C:** First-party; commands, data sources and the C baseline commit are given, but each case is a single /usr/bin/time run and the CPU and rustc version are not stated.

## Use it when

- You want minimap2 as a Rust library or in WebAssembly without C dependencies, with identical output

## Skip it when

- You only want faster alignment: a 1.15x mean gain from single runs is within what build flags or hardware can move
- You need the newest minimap2 features or the original authors' support; the translators say most users should start with the original

## How it is fast

A line-for-line port of minimap2's algorithms; the small gain is credited to a profile-guided rework of the RMQ chaining step rather than to the language.

## What it costs

- Lags upstream minimap2 releases and bug fixes

## Problems with the evidence

- Single run per case and no hardware stated
- Index loading is included in wall time and likely dominates these short runs
- LLM-mediated translation; the authors call it experimental and say it may add bugs

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Mapping benchmarks were run serially with `/usr/bin/time -v`, `-c`, and `-t 30`. Rust and C PAF outputs were byte-identical for every row.
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

> | HiFi 10k | `map-hifi` | yes | 55.63 s | 46.51 s | 1.196x | 17,430,108 KB | 15,787,840 KB | 0.906x | | ONT 10k | `lr:hq` | yes | 58.67 s | 48.12 s | 1.219x | 17,480,416 KB | 16,573,672 KB | 0.948x | | WGS 1M pairs | `sr` | yes | 58.70 s | 52.48 s | 1.119x | 8,662,260 KB | 8,784,792 KB | 1.014x | | Hi-C 1M pairs | `sr` | yes | 65.99 s | 62.37 s | 1.058x | 8,716,532 KB | 8,732,012 KB | 1.002x |
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

> Arithmetic mean mapping speedup is 1.15x original/Rust.
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

> * 2026-06-01: Perf-guided RMQ chaining optimization.
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

> Most users should probably first see if the existing original code works for them
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

> **This approach should still be considered experimental**.
>
> — [github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8…](https://github.com/henriksson-lab/minimap2-pure-rs/blob/3c429a1e14e6b9516b8f1b660b6db9537ebe11f9/README.md)

</details>
