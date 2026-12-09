# Merry (terminal coding agent)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust terminal coding agent that idles at 23.4 MiB, 5x less than Claude Code or Codex CLI at their start screens; no figures under load.

| | |
|---|---|
| **Beats** | Other terminal coding agents at idle: Claude Code 2.1.330, Codex CLI 0.171.0, Grok CLI 1.0.89, Antigravity CLI 1.5.13, OpenCode CLI 2.3.0 and DeepSeek Harness 0.2.2-rc.5 |
| **Claimed result** | Idle RSS after cold start: Merry 23.4 MiB (1.0×) vs Grok CLI 114.1 MiB (4.9×), Codex CLI 125.9 MiB (5.4×), Claude Code 126.5 MiB, peak 137.2 MiB (5.4×), OpenCode CLI 514.6 MiB, peak 703.7 MiB (22.0×), DeepSeek Harness server + Chrome 789.9 MiB (33.8×) |
| **Workload** | Cold-start each agent in a 120x40 PTY in the same repository, send no prompts, and read process-tree VmRSS and VmHWM after 8 seconds |
| **Metric** | Idle resident memory (VmRSS) and peak (VmHWM) |
| **Hardware** | Linux x86_64 machine (model not stated) |
| **OS** | Linux x86_64 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux (Landlock 5.13+), macOS, Windows (host mode) |
| **Install** | cargo install --locked merry-cli |
| **Links** | [repository](https://github.com/locez/merry) · [documentation](https://docs.rs/merry) · [benchmark](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md) |

## Verdict

The README table has Merry 0.1.1 idling at 23.4 MiB RSS against 125.9 MiB for Codex CLI and 126.5 MiB for Claude Code (5.4x), 514.6 MiB for OpenCode (22.0x) and 789.9 MiB for DeepSeek Harness with its headless Chrome (33.8x). Every figure is a cold start with zero prompts sent, read from /proc after 8 seconds, and Claude Code was still at its workspace-trust screen, so it measures idle footprint rather than memory during a coding session with context, tools and subprocesses. Codex CLI, at 5.4x, is itself a native Rust binary, so the gap is not simply Rust against a JavaScript runtime. No measurement script is published.

**Why tier C:** First-party table with agent versions and a written method; no script, machine model or repeat count.

## Use it when

- You run many agent sessions side by side on a memory-constrained machine

## Skip it when

- You care about memory during real sessions: only idle start-up is measured
- You depend on another agent's ecosystem, models or integrations

## How it is fast

Merry is a single static Rust binary with no JavaScript runtime, Python interpreter or background daemon, so an idle session holds little more than the TUI state.

## What it costs

- A young project (0.1.x) against established agents

## Problems with the evidence

- Idle, zero-prompt measurements only; Claude Code measured at its trust screen
- Codex CLI is also a native Rust binary and still measured 5.4x
- No script, machine or repeat count; versions move quickly

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Merry** | `0.1.1` | **23.4 MiB** | **23.4 MiB** | **1.0×** |
>
> — [github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd…](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md)

> | Grok CLI | `1.0.89` | 114.1 MiB | 114.1 MiB | 4.9× | | Codex CLI | `0.171.0` | 125.9 MiB | 125.9 MiB | 5.4× | | Claude Code | `2.1.330` | 126.5 MiB | 137.2 MiB | 5.4× |
>
> — [github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd…](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md)

> | OpenCode CLI | `2.3.0` | 514.6 MiB | 703.7 MiB | 22.0× | | DeepSeek Harness (server + Chrome) | `0.2.2-rc.5` | 789.9 MiB* | — | 33.8× |
>
> — [github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd…](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md)

> Measured on Linux `x86_64` by cold-starting each agent in a 120×40 PTY inside the same repository directory with zero prompts sent, reading total process-tree `VmRSS` / `VmHWM` from `/proc` after settling (8s).
>
> — [github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd…](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md)

> Claude Code was measured at its initial workspace trust screen.
>
> — [github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd…](https://github.com/locez/merry/blob/e8eee32f45b2fed218d3557f99e155cb8bb3fdd8/README.md)

</details>
