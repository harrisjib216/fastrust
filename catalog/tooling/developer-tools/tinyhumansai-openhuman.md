# OpenHuman (agent harness with a Rust core, SWE-bench footprint)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Agent harness with a compiled Rust core that used a fraction of Claude Code's memory and CPU per solved SWE-bench task, but solved 7 of 10 tasks to Claude Code's 10.

| | |
|---|---|
| **Beats** | Claude Code and five other agent harnesses (Codex, OpenCode, OpenClaw, Hermes, DeepSeek Harness) on the same model and container |
| **Claimed result** | SWE-bench Verified run, per solved task: wall time p50 19.8 s vs median of the other six 46.5 s (2.3x faster) and vs Claude Code 37.8 s; peak process memory 68 MB vs 523 MB median (7.7x less) and Claude Code 231 MB; CPU time 1.3 s vs 10.4 s median (8x less) and Claude Code 4.68 s. Resolved 7/10 vs Claude Code 10/10; cold start to first call 814 ms vs 269 ms |
| **Workload** | Ten SWE-bench Verified tasks run by seven agent harnesses with deepseek-v4.1-flash (reasoning high), 4 vCPU / 8 GB containers, every call metered |
| **Metric** | Per-solved-task wall time (p50), CPU time, peak process memory, tokens and cost |
| **Hardware** | 4 vCPU / 8 GB container per task (host not stated) |
| **OS** | Linux containers |
| **Last commit** | 2026-12-01 |
| **Platforms** | Desktop app, terminal app or headless server on macOS, Linux and Windows |
| **Install** | curl -fsSL https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh \| bash |
| **Links** | [repository](https://github.com/tinyhumansai/openhuman) · [documentation](https://tinyhumans.gitbook.io/openhuman) · [benchmark](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md) |

## Verdict

The raw run backs the per-task figures (19.8 s wall vs 37.8 s for Claude Code, 68 vs 231 MB process memory, 1.31 vs 4.68 s CPU), but they are medians over each harness's own solved tasks, and OpenHuman solved 7 of 10 where Claude Code solved 10 of 10, so its harder failures are left out. Its cold start to first model call was slower (814 ms vs 269 ms), and the run is ten tasks, which the summary itself calls indicative, not a ranking.

**Why tier C:** First-party, but the harness and raw results are public (tinyhumansai/openhuman-benchmarks) with the model, reasoning level and container limits stated; host hardware is not, and the sample is ten tasks.

## Use it when

- You run many agents on small machines and per-agent memory and CPU are the constraint
- Token cost per task matters more than solve rate on a cheap model

## Skip it when

- Solve rate matters most: Claude Code, OpenCode, Hermes and DeepSeek Harness each solved 10 of 10 where OpenHuman solved 7
- You need the fastest start to the first model call: Claude Code and Codex were faster

## How it is fast

The agent loop runs in one compiled Rust process instead of Node.js or Python, so it idles with little memory and CPU between model calls; a 4.6k-token static prompt and fewer model calls per task cut tokens and latency.

## What it costs

- GPL-3.0 licence
- Its lower token use comes partly from a smaller prompt and fewer calls, which may cost solve rate

## Problems with the evidence

- Per-task metrics are over each harness's own solved tasks, so harnesses that solved more include harder tasks
- Ten tasks only; the summary calls the differences indicative
- Host hardware is not stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> We ran seven harnesses on the same SWE-bench tasks, with the same model, API key and container, and metered every call. The setup and results are public in [openhuman-benchmarks](https://github.com/tinyhumansai/openhuman-benchmarks), so anyone can rerun them.
>
> — [github.com/tinyhumansai/openhuman/blob/b566c8270ba066034fe8d089bc3e…](https://github.com/tinyhumansai/openhuman/blob/b566c8270ba066034fe8d089bc3eca7b441edbec/README.md)

> | Wall time (p50) | **19.8 s** (2.3x faster) | 46.5 s | 28.4 s (OpenCode) | | Tokens | **167k** (2.6x fewer) | 435k | 370k (Codex) | | Cost | **$0.0077** (-36%) | $0.012 | $0.0077 (OpenCode, a tie) | | Peak memory | **68 MB** (7.7x less) | 523 MB | 123 MB (Codex) | | CPU time | **1.3 s** (8x less) | 10.4 s | 2.9 s (DeepSeek Harness) |
>
> — [github.com/tinyhumansai/openhuman/blob/b566c8270ba066034fe8d089bc3e…](https://github.com/tinyhumansai/openhuman/blob/b566c8270ba066034fe8d089bc3eca7b441edbec/README.md)

> model `deepseek/deepseek-v4.1-flash`, reasoning `high`, 4 vCPU / 8g per task, suite `swe`.
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> | resolved (SWE) / checks passed | **7/10 resolved** 🔴 | **10/10 resolved** 🟢 |
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> | task wall p50 (solved tasks) | **19.8 s** 🟢 | 37.8 s |
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> | cold start to first call p50 (solved tasks) | 814 ms | **269 ms** 🟡 |
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> | CPU time / solved task | **1.31 s** 🟢 | 4.68 s |
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> | peak RAM, process memory (solved tasks) | **68 MB** 🟢 | 231 MB |
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

> Small samples: treat differences as indicative, not a ranking.
>
> — [github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9…](https://github.com/tinyhumansai/openhuman-benchmarks/blob/960512f1a6fc090e9f54b9b3895f5e1bf06ba5e2/results/swe-x86-1/summary.md)

</details>
