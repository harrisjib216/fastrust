# vicut (Vim-motion text extraction and editing CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Headless Vim-motion editor for shell pipelines; its parallel --linewise mode beat single-threaded sed and awk by 1.7x-2.6x on 1M lines on a 16-core CPU.

| | |
|---|---|
| **Beats** | sed and awk (versions not stated) doing the same field reformatting |
| **Claimed result** | Wall-clock time, sed / awk / vicut --linewise: 25,000 lines 20.0ms / 13.7ms / 11.9ms; 100,000 lines 76.0ms / 51.6ms / 35.2ms; 1,000,000 lines 756.4ms / 499.1ms / 296.0ms. |
| **Workload** | Reformatting generated lines like '00001) Provider-1 (City-1, State-1) [924.05 km]' into ' ---- '-delimited fields, 25k to 1M lines |
| **Metric** | wall-clock time (ms) |
| **Hardware** | AMD Ryzen 9 9950X (16-core) |
| **OS** | Arch Linux |
| **Last commit** | 2025-06-24 |
| **Platforms** | Unix-like systems with a Rust toolchain |
| **Install** | cargo install vicut |
| **Links** | [repository](https://github.com/km-clay/vicut) · [documentation](https://github.com/km-clay/vicut/wiki) · [benchmark](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md) |

## Verdict

On a generated 1,000,000-line file vicut --linewise took 296.0ms against 756.4ms for sed and 499.1ms for awk (2.6x and 1.7x, derived from page data), but vicut spreads lines over all cores of a 16-core Ryzen 9 9950X while sed and awk run on one, and the README concedes that awk and sed are faster for full-buffer processing. A parallelism win on one many-core machine, not a faster text engine.

**Why tier C:** First-party; dataset generator command, exact commands and CPU/OS are given, but single wall-clock numbers with no run count, and sed/awk implementations and versions are unstated.

## Use it when

- You think in Vim motions and want to script field extraction or edits, on large inputs and many-core machines

## Skip it when

- Whole-buffer edits or small inputs, where the README says sed and awk are faster
- Few-core machines, where the parallel advantage shrinks

## How it is fast

--linewise treats each input line as an independent buffer and processes lines in parallel with rayon; sed and awk are single-threaded streams.

## What it costs

- Vim command syntax is terser but less familiar to non-Vim users than sed/awk

## Problems with the evidence

- 16 cores against single-threaded tools
- No run counts or sed/awk versions (GNU vs mawk/BWK awk matters)
- The awk command in the 25,000-line table uses ' --- ' rather than ' ---- '

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> While tools like `awk` and `sed` do beat `vicut` in speed for full-buffer processing, `vicut`'s `--linewise` mode emulates the stream processing behaviors of `awk` and `sed` by treating each line of input as an independent buffer, and processing each in parallel.
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> ### 25,000 lines
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 20.0ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 13.7ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 11.9ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> ### 100,000 lines
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 76.0ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 51.6ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 35.2ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> ### 1,000,000 lines
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 756.4ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 499.1ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> | 296.0ms          |
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

> *Benchmark recorded using an AMD Ryzen 9 9950X (16-Core) running Arch Linux*
>
> — [github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60c…](https://github.com/km-clay/vicut/blob/0a69173fbd18f42f7f735d75564922e56b60ce34/README.md)

</details>
