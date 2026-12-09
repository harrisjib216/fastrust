# thefuck-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of thefuck with 19 rules; starts 56x faster but corrects only about 2x faster.

| | |
|---|---|
| **Beats** | thefuck 3.32 (Python 3.11.6) |
| **Claimed result** | Startup time 2.7 ms vs 151 ms (56x faster); correction time 112 ms vs 233 ms (2.1x faster); memory 1.8 MB vs 36 MB |
| **Workload** | Start-up (--version) and producing a correction for a mistyped command in ZSH 5.9. |
| **Metric** | time and memory |
| **Hardware** | Apple Silicon (M-series) |
| **OS** | macOS 14.x (Sonoma) |
| **Toolchain** | Rust 1.75+ (release build with LTO) |
| **Measured** | 2026-02 |
| **Last commit** | 2026-02-27 |
| **Platforms** | macOS, Linux (Bash, Zsh, Fish) |
| **Install** | Build from source (cargo build --release) |
| **Links** | [repository](https://github.com/dianyo/thefuck-rs) · [benchmark](https://github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049cb80125/BENCHMARKS.md) |

## Verdict

Start-up is 2.7 ms against 151 ms (56x), but a correction, the thing users wait for, is 112 ms against 233 ms (2.1x), and the Rust port ships 19 built-in rules, a small subset of the Python project's, so many corrections thefuck makes aren't attempted.

**Why tier D:** First-party summary numbers with only "Apple Silicon (M-series)" and versions; the correction workload isn't described.

## Use it when

- You use thefuck mostly for the common mistakes its 19 rules cover and notice its start-up delay

## Skip it when

- You rely on thefuck's wider rule set or custom Python rules

## How it is fast

A native binary with rules compiled in, so there is no Python interpreter start-up or dynamic rule loading before matching the failed command.

## What it costs

- Rules are compiled in; adding one needs a rebuild

## Problems with the evidence

- No description of which commands were corrected or how many runs
- Start-up is timed with --version, not with a correction
- Far fewer rules than the Python project

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> | **Startup time** | 2.7 ms | 151 ms | **⚡ 56x faster** | | **Correction time** | 112 ms | 233 ms | **⚡ 2.1x faster** | | **Memory usage** | 1.8 MB | 36 MB | **📉 20x less** |
>
> — [github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049…](https://github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049cb80125/BENCHMARKS.md)

> Real-world performance comparison between **thefuck-rs** (Rust on ZSH 5.9) and **thefuck** (The Fuck 3.32 using Python 3.11.6).
>
> — [github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049…](https://github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049cb80125/BENCHMARKS.md)

> - **OS**: macOS 14.x (Sonoma) - **CPU**: Apple Silicon (M-series) - **Rust**: 1.75+ (release build with LTO)
>
> — [github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049…](https://github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049cb80125/BENCHMARKS.md)

> - 🧠 **19 built-in rules** - Covers common mistakes
>
> — [github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049…](https://github.com/dianyo/thefuck-rs/blob/11ed098cdca959cf546152b3e31aae049cb80125/README.md)

</details>
