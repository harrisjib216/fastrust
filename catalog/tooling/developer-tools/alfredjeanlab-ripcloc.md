# ripcloc (line-of-code counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Line-of-code counter 2-4x faster than scc and tokei and over 100x faster than cloc on whole repositories, with less memory.

| | |
|---|---|
| **Beats** | cloc 2.10 (Perl), the classic line counter; tokei 15.0.0 and scc 4.1.0, the usual faster counters |
| **Claimed result** | linux tree 230ms vs scc 676ms (2.9x), tokei 942ms (4.1x), cloc 123s (537x); rust tree 107ms vs 189ms, 360ms, 20.5s; same files counted: C in linux 178ms vs scc 434ms (2.4x), tokei 769ms (4.3x); single file 2.9ms vs cloc 118ms (41x) |
| **Workload** | Count lines of whole pinned repositories (linux, rust, react, rails) with each tool's defaults, then an equal-work run where every tool counts the same files. |
| **Metric** | wall time (mean of 10 warm-cache runs, one for cloc); peak memory |
| **Hardware** | AMD EPYC-Milan, 15 of 16 dedicated vCPUs, 61 GB |
| **OS** | Ubuntu 26.04, Linux 7.0 |
| **Toolchain** | ripcloc 1.0.0 release build |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Linux, macOS |
| **Install** | cargo install ripcloc (or brew install alfredjeanlab/tap/ripcloc) |
| **Links** | [repository](https://github.com/alfredjeanlab/ripcloc) · [documentation](https://crates.io/crates/ripcloc) · [benchmark](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md) |

## Verdict

On the Linux kernel tree ripcloc took 230 ms against 676 ms for scc, 942 ms for tokei and 123 s for cloc; when every tool counts the same files it is still 2.4x faster than scc and 4.3x faster than tokei, and it uses the least memory. "More than 150x faster than cloc" holds on whole repositories (133-537x), but only 41x on a single file.

**Why tier A:** Public benchmark suite with pinned corpora and raw CSV, run on stated hardware (AMD EPYC-Milan, 15 pinned vCPUs, Ubuntu 26.04) with tool versions recorded.

## Use it when

- Counting large monorepos often, e.g. in CI or agent loops
- You want source/test attribution per project

## Skip it when

- You need scc's complexity estimates or cloc's exact language rules

## How it is fast

Parallel directory walk and per-file counting in compiled Rust with a small working set, against cloc's single-threaded Perl regex passes.

## What it costs

- Text output may change between releases; scripts should use JSON output

## Problems with the evidence

- First-party benchmark
- Tools disagree about which files are code; default-settings rows count different files

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> It is typically nearly three times faster than similar tools, uses less memory, and is more than 150x faster than `cloc`.
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> | linux | **230ms** | 676ms (2.9x) | 942ms (4.1x) | 123s (537x) |
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> | rust | **107ms** | 189ms (1.8x) | 360ms (3.4x) | 20.5s (192x) |
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> | single file | **2.9ms** | 19ms (6.7x) | 7.5ms (2.6x) | 118ms (41x) |
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> | C and headers in linux | 65,049 | **178ms** | 434ms (2.4x) | 769ms (4.3x) |
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> | linux, 90,000 files | **63 MiB** | 363 MiB | 272 MiB |
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> Times are the means of ten runs on a warm cache (one for cloc), and memory the median of three, pinned to 15 of 16 dedicated AMD EPYC vCPUs running Ubuntu 26.04.
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/README.md)

> cpu: AMD EPYC-Milan Processor, cpus 1-15 of 16
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/bench/runs/2026-11-20-ubuntu2604-fuzz-aeb7c76/summary)

> tokei: tokei 15.0.0 compiled with serialization support: json
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/bench/runs/2026-11-20-ubuntu2604-fuzz-aeb7c76/summary)

> cloc: 2.10
>
> — [github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc3994355…](https://github.com/alfredjeanlab/ripcloc/blob/727c1382d3f1eca66148cc39943558a380882599/bench/runs/2026-11-20-ubuntu2604-fuzz-aeb7c76/summary)

</details>
