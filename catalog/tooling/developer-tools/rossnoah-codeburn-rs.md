# codeburn-rs (cburn, AI coding token-usage dashboard, against codeburn)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Archived Rust rewrite of the codeburn token-usage dashboard: about 100x faster cold and 335x with caches; the 600x headline compares a cached report against nothing.

| | |
|---|---|
| **Beats** | codeburn (TypeScript), launched with npx codeburn |
| **Claimed result** | M1 Pro MacBook Pro, hyperfine: cached output 6.0 ms vs N/A (~610x); cached sources 10.9 ms vs 3.66 s (~335x); cold (no cache) 76 ms vs 7.71 s (~101x). Headline: 600x faster |
| **Workload** | Building the usage report for Claude, Codex, Opencode, Pi and Copilot session logs on one developer's machine |
| **Metric** | wall time per invocation (hyperfine mean) |
| **Hardware** | MacBook Pro, Apple M1 Pro, 16 GB RAM, 1 TB SSD |
| **OS** | macOS |
| **Last commit** | 2026-06-11 |
| **Platforms** | macOS and Linux (Homebrew tap, shell installer, or cargo install from git) |
| **Install** | cargo install --git https://github.com/rossnoah/codeburn-rs |
| **Links** | [repository](https://github.com/rossnoah/codeburn-rs) · [benchmark](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md) |

## Verdict

The 600x headline is the ~610x row, where cburn prints a cached report in 6.0 ms and the JavaScript tool has no comparable path (N/A). With both sides reading their source caches the measured gap is 10.9 ms vs 3.66 s (~335x), and from a cold cache 76 ms vs 7.71 s (~101x); the JavaScript times include npx launching Node and resolving the package. The repository is archived and no longer maintained.

**Why tier C:** First-party; the hyperfine script is in the repository and the machine is named, but the input is the author's own local usage history and run counts for the table are not stated.

## Use it when

- You ran codeburn often enough that its multi-second startup mattered

## Skip it when

- You need a maintained tool: the repository is archived
- You use Cursor: its parser is disabled because Cursor stopped writing per-call token counts

## How it is fast

A native binary with no Node.js or npx startup, parsing session logs with serde in Rust, keeping per-source caches and a static-report output cache so repeat runs skip parsing entirely.

## Problems with the evidence

- The ~610x row has no JavaScript counterpart (N/A)
- JavaScript timings include npx startup
- One machine and one user's data

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> This project is no longer maintained.
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md)

> See where your AI coding tokens go — <b>600× faster</b>
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md)

> Measured with hyperfine on a MacBook Pro (M1 Pro, 16GB, 1TB) against `npx codeburn`.
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md)

> | Cached output   | 6.0 ms  | N/A            | ~610×   | | Cached sources  | 10.9 ms | 3.66 s         | ~335×   | | Cold (no cache) | 76 ms   | 7.71 s         | ~101×   |
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md)

> # Benchmark the Rust `cburn` binary against the published JS version # (via `npx codeburn`). Uses hyperfine and reports means + the speedup ratio.
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/bench.sh)

> **Cursor support is currently disabled.**
>
> — [github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5d…](https://github.com/rossnoah/codeburn-rs/blob/746c50bca9e031e578fd2a690d1c5da689ebb827/README.md)

</details>
