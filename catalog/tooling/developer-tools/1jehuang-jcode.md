# jcode (terminal coding-agent harness)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust coding-agent harness that starts in tens of milliseconds against about 3.5 s for Claude Code, though its README (183.9×) and website (72.2×) disagree on the multiple.

| | |
|---|---|
| **Beats** | Claude Code (Node.js; 2.1.267 on the website), with Codex CLI, OpenCode and pi also measured |
| **Claimed result** | Time until typed text appears, 10 interactive launches: README jcode 19.1 ms vs pi 596.4 ms, Codex CLI 905.8 ms, OpenCode 1047.9 ms, Claude Code 3512.8 ms (183.9× slower); website jcode 48.7 ms vs the same Claude Code 3512.8 ms (72.2× slower). RAM per additional headless session: README jcode ~3.3 MB vs Claude Code ~169.3 MB (51.3× more RAM) |
| **Workload** | Launch each agent CLI interactively in a pseudo-terminal, type a probe string and time until it is rendered on screen (10 launches each); separately, measure the extra memory of each additional session |
| **Metric** | latency (time to first input) and memory per session |
| **Toolchain** | jcode release build (v0.92.14 on the website); Claude Code 2.1.267 |
| **Measured** | 2026-10-21 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux and Windows |
| **Install** | brew install jcode, or curl -fsSL https://jcode.sh/install \| bash |
| **Links** | [repository](https://github.com/1jehuang/jcode) · [documentation](https://jcode.sh/docs) · [benchmark](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/README.md#benches) |

## Verdict

Both of jcode's own pages put its start-up in tens of milliseconds against seconds for Claude Code, so the direction holds. The multipliers do not agree, though. The README gives jcode 19.1 ms to first input and Claude Code 3512.8 ms (183.9× slower). The website reuses exactly the same competitor times (pi 596.4 ms, Codex CLI 905.8 ms, OpenCode 1047.9 ms, Claude Code 3512.8 ms) against a jcode time of 48.7 ms, which makes Claude Code 72.2× slower. Memory per extra session differs between the pages too (3.3 MB vs 10.4 MB for jcode). No hardware is given, and the competitors' launch times can include their own network and auth start-up.

**Why tier C:** First-party. The PTY-driven start-up and memory scripts are in the repository, and the website names the jcode and Claude Code versions, but no machine or OS is stated, and the README and website disagree on jcode's own numbers.

## Use it when

- Running many agent sessions at once on one machine, where per-session memory adds up
- You open and close agent sessions often and the seconds of start-up are noticeable

## Skip it when

- One long-running session, where start-up is a one-off and model latency dominates every turn
- You depend on a specific vendor CLI's features or integrations

## How it is fast

jcode is a native binary whose sessions are managed by a shared server process, so a new session starts without booting a JavaScript runtime and adds only a few megabytes. Claude Code, OpenCode and pi run on Node.js or Bun and load their runtime and UI before accepting input. Codex CLI, whose core is Rust, still took 905.8 ms, so the implementation language is not the whole story; what each tool does at start-up matters as much.

## What it costs

- A newer, smaller project than the vendor CLIs it compares with
- Uses a shared server process for sessions, which is a different model from one self-contained CLI per session

## Problems with the evidence

- README and website report different jcode times (19.1 ms vs 48.7 ms) against identical competitor times, so the multipliers are not one consistent run
- No hardware or OS stated
- Competitor start-up may include update checks, auth and network calls that a fresh jcode launch does not make
- Start-up and idle memory only; task quality and model latency are not part of these numbers

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Time until typed text appears on screen, across 10 interactive launches.
>
> — [github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf59…](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/README.md)

> | **jcode** | **19.1 ms** | baseline | | **pi** | 596.4 ms | **31.2× slower** | | **Codex CLI** | 905.8 ms | **47.4× slower** | | **OpenCode** | 1047.9 ms | **54.9× slower** | | **Claude Code** | 3512.8 ms | **183.9× slower** |
>
> — [github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf59…](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/README.md)

> | **jcode** | **71.3 MB** | **~3.3 MB** | baseline |
>
> — [github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf59…](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/README.md)

> | **Claude Code** | 272.9 MB | ~169.3 MB | **51.3× more RAM** |
>
> — [github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf59…](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/README.md)

> Measured: jcode v0.92.14, Claude Code 2.1.267.
>
> — [jcode.sh](https://jcode.sh)

> jcode 48.7 ms 48.7 ms baseline
>
> — [jcode.sh](https://jcode.sh)

> Claude Code 3512.8 ms 3512.8 ms 72.2× slower
>
> — [jcode.sh](https://jcode.sh)

> jcode ~10.4 MB ~10.4 MB 1.1× more RAM
>
> — [jcode.sh](https://jcode.sh)

> Measures two UX-focused metrics for interactive PTY launches: 1. time to first visible content 2. time until typed probe text appears on the rendered screen (input-ready)
>
> — [github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf59…](https://github.com/1jehuang/jcode/blob/0f1c1cf5421539ef4fef52f4aab510d6cf594c06/scripts/bench_startup_visible_ready.py)

</details>
