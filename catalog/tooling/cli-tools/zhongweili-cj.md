# cj (jc rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of jc's 230+ command-output parsers; 3-8.5x faster than jc on large inputs and up to 22x on start-up.

| | |
|---|---|
| **Beats** | jc 1.25.6 (Python 3.11), which converts command output to JSON |
| **Claimed result** | cj 0.1.0 vs jc 1.25.6: --help 59.3 ms vs 2.7 ms (22.0x); --arp (3 lines) 34.0 ms vs 2.5 ms (13.6x); --dmidecode (11,810 lines) 41.6 ms vs 4.9 ms (8.5x); --git-log (33,717 lines) 95.7 ms vs 20.8 ms (4.6x); --pkg-index-deb (29,735 lines) 96.0 ms vs 32.0 ms (3.0x) |
| **Workload** | hyperfine timings of whole invocations: start-up (--help), small outputs (arp, df, ifconfig, mount, ps) and large inputs (dmidecode, du, git log, a Debian package index). |
| **Metric** | time (wall clock per invocation) |
| **Hardware** | Apple Silicon (M-series) |
| **OS** | macOS |
| **Measured** | 2026-04 |
| **Last commit** | 2026-04-02 |
| **Platforms** | Linux, macOS |
| **Install** | Build from source (cargo build --release); the cj name on crates.io is an unrelated crate |
| **Links** | [repository](https://github.com/zhongweili/cj) · [benchmark](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md) |

## Verdict

The "5-22x faster" headline's top end is start-up alone: --help takes 2.7 ms against 59.3 ms (22.0x). On the README's large inputs, where parsing dominates, cj is 3.0x to 8.5x faster, for example 32.0 ms against 96.0 ms on a 29,735-line Debian package index. Each invocation runs at most about 0.1 s with either tool, so the gain is mostly Python's start-up.

**Why tier C:** First-party hyperfine runs with tool versions, on an unspecified Apple Silicon machine, without the inputs or commands published.

## Use it when

- Shell scripts call jc in loops, where Python start-up dominates
- You want jc-compatible JSON without a Python install

## Skip it when

- You call jc as a Python library rather than a command
- Inputs are small and run once: both finish in tens of milliseconds

## How it is fast

A native binary with no interpreter or module imports to load, so start-up is about 3 ms instead of about 60 ms, and parsers compiled to native code instead of interpreted Python.

## What it costs

- A second implementation of jc's parsers to keep in step with jc

## Problems with the evidence

- The 22x is start-up, not parsing
- Machine not named beyond Apple Silicon; inputs not published
- Output compatibility is checked against jc's 687 fixtures, not every real-world variant

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Measured with [hyperfine](https://github.com/sharkdp/hyperfine) on Apple Silicon (M-series), comparing cj 0.1.0 against jc 1.25.6 (Python 3.11).
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

> | `--help` (no parsing) | 59.3 ms | 2.7 ms | **22.0x** |
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

> | `--arp` | 3 | 34.0 ms | 2.5 ms | **13.6x** |
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

> | `--dmidecode` | 11,810 | 41.6 ms | 4.9 ms | **8.5x** |
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

> | `--git-log` | 33,717 | 95.7 ms | 20.8 ms | **4.6x** | | `--pkg-index-deb` | 29,735 | 96.0 ms | 32.0 ms | **3.0x** |
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

> | Parsing speed | baseline | **5-22x faster** |
>
> — [github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43…](https://github.com/zhongweili/cj/blob/88de988f35f7b29ab0581f7f74948bb4b4b43fbc/README.md)

</details>
