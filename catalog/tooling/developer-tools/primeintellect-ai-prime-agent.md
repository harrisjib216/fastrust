# Prime Agent (Rust rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Prime Intellect's terminal coding agent, rewritten from TypeScript to Rust; about 14x faster to an input-ready prompt with 4-6x less memory.

| | |
|---|---|
| **Beats** | Prime Agent's previous TypeScript implementation (on a JavaScript runtime); Claude Code, Codex CLI, Pi and Hermes Agent also measured |
| **Claimed result** | TypeScript vs Rust after hillclimbing: cold start input-ready latency 736.1 ms vs 51.9 ms (14.18 × faster), warm start 552.3 vs 41.4 ms (13.34 ×), process-tree RSS with a 10 MiB session 1,130.0 vs 237.3 MB (4.76 × smaller), installed size 172.1 vs 59.6 MB, agents view switch 78.0 vs 12.8 ms (6.09 ×). The first Rust port before tuning: 293.3 ms cold start and 206.7 MB installed |
| **Workload** | Launching the terminal coding agent until input is ready (cold and warm), the memory of the process tree with a large session loaded, installed size, and agents-view switching latency. |
| **Metric** | latency (startup), memory (RSS), install size |
| **Measured** | 2026-10-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux, Windows x64 (beta) |
| **Install** | curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh \| sh, or Homebrew |
| **Links** | [repository](https://github.com/PrimeIntellect-ai/prime-agent) · [benchmark](https://www.primeintellect.ai/blog/prime-agent-rust) |

## Verdict

The Rust rewrite reaches an input-ready prompt in 51.9 ms against 736.1 ms for the TypeScript version (14x) and holds a 10 MiB session in 237.3 MB against 1,130.0 MB. These are startup, UI and memory figures; model-bound agent work is not measured.

**Why tier C:** First-party figures with the harness (pa-perf) in the repository, but the blog gives no machine or run count for the comparison and says comparisons should be interpreted with caution.

## Use it when

- You start agent sessions often or run many in parallel, where startup and per-process memory add up
- Large sessions that made the TypeScript version slow to open or switch

## Skip it when

- Throughput of model-bound work is what you care about: the figures cover startup, UI latency and memory only

## How it is fast

A native binary with no JavaScript runtime or garbage collector to start; one daemon streams model output and runs tools on threads, so rendering and session parsing no longer compete with keyboard input on a single event loop. A later profiling pass ("hillclimbing") cut startup from 293.3 ms to 51.9 ms.

## What it costs

- A rewritten codebase whose parity with the TypeScript behaviour rests on the project's own checks

## Problems with the evidence

- First-party; hardware and run counts for the comparison are not stated
- The rewrite was produced largely by the agent itself, per the blog
- The untuned Rust port was larger to install than the TypeScript version (206.7 vs 172.1 MB)

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> TS Version Rust before Hillclimb Rust after Hillclimb Cold start Input-ready latency 14.18 × faster 736.1 ms 293.3 ms 51.9 ms Warm start Input-ready latency 13.34 × faster 552.3 ms 276.7 ms 41.4 ms Large-session memory Process-tree RSS · 10 MiB session 4.76 × smaller 1,130.0 MB 554.9 MB 237.3 MB Installed size Complete installation 2.89 × smaller 172.1 MB 206.7 MB 59.6 MB Agents view View-switch l…
>
> — [primeintellect.ai/blog/prime-agent-rust](https://www.primeintellect.ai/blog/prime-agent-rust)

> External harness results were measured with our custom runtime suite. Without a common benchmark standard, comparisons should be interpreted with caution.
>
> — [primeintellect.ai/blog/prime-agent-rust](https://www.primeintellect.ai/blog/prime-agent-rust)

</details>
