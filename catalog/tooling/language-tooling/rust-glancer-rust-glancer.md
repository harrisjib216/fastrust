# Rust Glancer (low-memory Rust language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust language server that keeps its index on disk: idle RAM under 100 MB, restarts several times faster than rust-analyzer, and roughly equal editing latency.

| | |
|---|---|
| **Beats** | rust-analyzer with cache priming on and proc macros, build-script evaluation and diagnostics off |
| **Claimed result** | bevy restart: ready in 1.87 s vs 10.52 s, first result 1.89 s vs 7.23 s; bevy user simulation waiting 664 ms vs 1.52 s; helix 252 ms vs 216 ms; rust-analyzer tree 144 ms vs 133 ms; bevy hover 7 ms vs 240 ms but save-and-read-changed-type 1.34 s vs 13 ms; idle RAM <100mb (no rust-analyzer figure). Launch post: full indexing 8 seconds vs 13 seconds on an M4 Max |
| **Workload** | Scripted LSP sessions (restart, first editor hints, isolated requests, synthetic edits, user simulation) on bevy, datafusion, helix, ripgrep, rust-analyzer and other workspaces, 5 paired trials each |
| **Metric** | median wait time for LSP actions; time to server ready |
| **Hardware** | MacBook Pro M4 Max, 36 GB (also M1 Max 32 GB and Intel Core i9-11900H reports) |
| **OS** | macOS (also Debian) |
| **Toolchain** | Rust Glancer 0.5.0 built with Rust 1.100.0; rust-analyzer version not stated |
| **Measured** | 2026-11-24 |
| **Last commit** | 2026-12-04 |
| **Platforms** | macOS, Linux; VS Code, OpenVSX, Zed and Neovim clients |
| **Install** | VS Code/OpenVSX extension, or a release binary configured in your editor |
| **Links** | [repository](https://github.com/rust-glancer/rust-glancer) · [documentation](https://rust-glancer.github.io/docs) · [benchmark](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html) |

## Verdict

The 0.5.0 benchmark report supports 'matching rust-analyzer performance' rather than beating it: on bevy the simulated editing session waited 664 ms in total vs 1.52 s, but on helix (252 ms vs 216 ms) and rust-analyzer's own tree (144 ms vs 133 ms) Rust Glancer was slightly slower. Restarting is where it clearly wins (bevy ready in 1.87 s vs 10.52 s) because it reloads its on-disk index while rust-analyzer re-indexes. The memory claim (idle under 100 MB) has no rust-analyzer figure next to it, and both servers ran without proc macros, which Rust Glancer doesn't support yet.

**Why tier C:** First-party benchmark with a public harness (just compare-lsp) and named machines, but the rust-analyzer version isn't recorded on the report and there is no independent run.

## Use it when

- rust-analyzer's memory use is a problem on a small machine or with many projects open
- You restart editors or LSP servers often on large workspaces

## Skip it when

- You depend on proc-macro expansion, which Rust Glancer doesn't support yet
- You need rust-analyzer's completeness and fastest repeat requests

## How it is fast

It indexes the workspace eagerly and stores the frozen analysis on disk (through its Ajika query database), loading only what a request needs; a name index over impl blocks and module summaries let queries skip data, and the saved index is reused after an editor restart instead of re-indexing.

## What it costs

- Some actions are much slower: reading a changed type after a save took 1.34 s vs 13 ms on bevy
- Index data on disk instead of in memory

## Problems with the evidence

- First-party benchmark; the author says the comparison is not exactly apples to apples
- Proc macros, build scripts and diagnostics were disabled for rust-analyzer to match
- No measured rust-analyzer memory figure is published alongside the <100 MB claim
- Built with heavy LLM use, per the README

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> bevy Restart ? rust-analyzer 5/5 7.23 s 10.52 s 0 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy Restart ? Rust Glancer 5/5 1.89 s 1.87 s 0 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy User simulation ? rust-analyzer 65/65 8.81 s 13.85 s 1.52 s
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy User simulation ? Rust Glancer 65/65 9.83 s 9.82 s 664 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> helix User simulation ? rust-analyzer 65/65 2.98 s 3.03 s 216 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> helix User simulation ? Rust Glancer 65/65 3.50 s 3.38 s 252 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> rust-analyzer User simulation ? rust-analyzer 65/65 2.57 s 3.18 s 133 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> rust-analyzer User simulation ? Rust Glancer 65/65 3.60 s 3.56 s 144 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy Synthetic edit ? rust-analyzer Hover call 5/5 240 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy Synthetic edit ? Rust Glancer Hover call 5/5 7 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy Synthetic edit ? rust-analyzer Save and read changed type 5/5 13 ms
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> bevy Synthetic edit ? Rust Glancer Save and read changed type 5/5 1.34 s
>
> — [rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html](https://rust-glancer.github.io/assets/2026-11-24-0_5_0/report.html)

> To make the configuration similar, I enable cache priming for rust-analyzer, but disable proc macros (Rust Glancer doesn't support them yet), build script evaluation (Rust Glancer only does it passively, so that it's driven by user), and diagnostics.
>
> — [rust-glancer.github.io/blog/0-5-0/](https://rust-glancer.github.io/blog/0-5-0/)

> MacOS, Macbook pro M4 max, 36GB
>
> — [rust-glancer.github.io/blog/0-5-0/](https://rust-glancer.github.io/blog/0-5-0/)

> it's not exactly an apples-to-apples comparison, because Rust Glancer is still less complete than rust-analyzer
>
> — [rust-glancer.github.io/blog/0-5-0/](https://rust-glancer.github.io/blog/0-5-0/)

> Idle RAM usage is extremely low, <100mb even for big projects.
>
> — [github.com/rust-glancer/rust-glancer/blob/7994b0c708998f740708e8151…](https://github.com/rust-glancer/rust-glancer/blob/7994b0c708998f740708e8151e1bd517e9abac7e/docs/src/intro/INTRO.md)

> MacBook Pro M4 Max, 36GB (2025) Rust Glancer 5 seconds 8 seconds MacBook Pro M4 Max, 36GB (2025) rust-analyzer 6 seconds 13 seconds
>
> — [rust-glancer.github.io/blog/hello-world/](https://rust-glancer.github.io/blog/hello-world/)

</details>
