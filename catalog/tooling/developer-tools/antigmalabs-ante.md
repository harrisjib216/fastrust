# Ante (terminal coding agent, resource footprint)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Mixed licensing · `Rust` · `Apache-2.0` · 🟢 active

> Rust coding agent that used about 7x less peak memory than Claude Code on 20 parallel tasks, while taking about 50% longer wall time.

| | |
|---|---|
| **Beats** | Claude Code (and Opencode) running the same 20 tasks in parallel in Docker |
| **Claimed result** | Same 20 tasks in parallel in Docker, Ante vs Claude Code: peak memory 1968 vs 13877 MiB (~7x less), average CPU 1.3% vs 12.1% (~9x less), total disk read/write 24/2785 MB vs 17444/15116 MB (headline ~5x less disk I/O); wall time 940 s vs 627 s (Ante slower) |
| **Workload** | 20 agent tasks run in parallel inside Docker with identical constraints, CPU, memory and disk sampled throughout |
| **Metric** | Peak/average CPU %, memory (MiB), disk usage and I/O (MB), wall time (s) |
| **OS** | Docker containers (host not stated) |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS (prebuilt binary) |
| **Install** | curl -fsSL https://ante.run/install.sh \| bash |
| **Links** | [repository](https://github.com/antigmalabs/ante) · [documentation](https://docs.antigma.ai/benchmarks/compare_table) · [benchmark](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md) |

## Verdict

The resource table supports less memory (peak 1968 vs 13877 MiB) and lower average CPU (1.3% vs 12.1%) than Claude Code, but the same table shows Ante took 940 s of wall time against Claude Code's 627 s, which lowers average CPU by itself. The models, tasks, machine and Docker limits are not given, and the headline '~5x less disk I/O' matches no column (total I/O is 2,809 vs 32,560 MB, about 11.6x; peak disk usage about 3.2x) (derived from page data).

**Why tier C:** First-party docs page with a full metrics table, but no harness, hardware, task list or model configuration, and the agent core is a closed preview binary.

## Use it when

- You run many agent instances in parallel on one machine and memory or disk I/O is the limit
- You want a small single-binary agent that can also run local models

## Skip it when

- You care about time to finish a batch: in this run Claude Code finished the 20 tasks sooner
- You need an agent whose core you can build from source: the agent binary is not yet open source

## How it is fast

One native process with grep and git built in replaces the Node.js runtime and the child processes a JavaScript agent spawns for its tools, which keeps memory and disk traffic low.

## What it costs

- Closed-source preview binary; only SDK and tooling crates are Apache-2.0

## Problems with the evidence

- Models, task set, host and container limits are not stated, so different agents may have done different amounts of work
- Average CPU is per wall-clock second, so a longer run lowers it
- The '~5x less disk I/O' headline does not match the table's totals

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Mass parallelism only pays off if a single agent is cheap enough to multiply. To measure that, we ran the same 20 tasks in parallel through Ante, Claude Code, and Opencode, each inside Docker with identical constraints, and recorded CPU, memory, and disk usage throughout the run.
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> Headline result: Ante uses **~7× less peak memory**, **~9× less average CPU**, and **~5× less disk I/O** than Claude Code on the same workload.
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> | **Ante** | 940 | | **Claude** | 627 | | **Opencode** | 1076 |
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> | **Ante** | 94.4 | 1.3 | 6.2 | 12.3 | | **Claude** | 89.5 | 12.1 | 31.0 | 43.4 |
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> | **Ante** | 1968 | 683 | 1489 | 1550 | | **Claude** | 13877 | 3685 | 8927 | 9535 |
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> | **Ante** | 24 | 2785 | | **Claude** | 17444 | 15116 |
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/docs-site/docs/benchmarks/compare_table.md)

> - **Prebuilt binary & roadmap:** The `ante` binary is free for personal and commercial use under the Binary Preview Terms. We are refactoring and open-sourcing the agent core piece by piece;
>
> — [github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2…](https://github.com/antigmalabs/ante/blob/64cf882b1f5fc6c42143aee3fd79d0dbe2289a6b/README.md)

</details>
