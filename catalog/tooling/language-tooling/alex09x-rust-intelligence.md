# Rust Intelligence (ridx language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust language server that reads definitions and types from an index written during cargo check, peaking at 82 MB on serde and 940 MB on Bevy where rust-analyzer used 1.4 GB and 10.8 GB.

| | |
|---|---|
| **Beats** | rust-analyzer 1.98.1, the standard Rust language server |
| **Claimed result** | Server process peak memory, ridx / rust-analyzer: serde 82 MB / 1.4 GB; tokio 225 MB / 3.2 GB; rust-analyzer 468 MB / 4.3 GB; bevy 940 MB / 10.8 GB (with child processes 507 MB / 1.4 GB, 225 MB / 3.3 GB, 3.0 GB / 4.4 GB, 7.4 GB / 11.0 GB). CPU for the session: 4.10 s / 7.18 s, 2.58 s / 38.1 s, 36.4 s / 57.5 s, 72.8 s / 215.9 s. Start until ready: 0.12 s / 3.32 s, 0.41 s / 5.97 s, 0.91 s / 5.53 s, 1.42 s / 16.4 s. Matrix p50 workspace symbol search on ripgrep 4.53 ms vs 922 µs (rust-analyzer faster); completion 174 µs vs 2.38 ms |
| **Workload** | A scripted LSP session per repository (serde, tokio, rust-analyzer, Bevy): 40 files opened one by one with document symbols, semantic tokens, folding and inlay hints, then hover, definition, type definition, highlight, references and completion at sampled positions, and an edit; servers run one after the other |
| **Metric** | peak RSS of the server process (and with children); CPU seconds for the session; time until ready |
| **Hardware** | AMD Ryzen 9 7950X, 64 GB |
| **OS** | Linux 6.8 |
| **Toolchain** | Rust 1.98.1 (pinned in rust-toolchain.toml); ridx 0.3.16 |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux (x86_64, arm64), macOS (Apple Silicon, Intel), Windows (x86_64); VS Code extension |
| **Install** | curl -fsSL https://rust-intelligence.com/install.sh \| sh (or build ridx and ridx-driver from crates.io with Rust 1.98.1 and rustc-dev) |
| **Links** | [repository](https://github.com/alex09x/rust-intelligence) · [documentation](https://docs.rs/ridx) · [benchmark](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md) |

## Verdict

In the same scripted 40-file editor session, the ridx server process peaked at 82 MB against rust-analyzer's 1.4 GB on serde and 940 MB against 10.8 GB on Bevy, used 4.10 s against 7.18 s of CPU on serde and 72.8 s against 215.9 s on Bevy, and was ready in 0.12-1.42 s against 3.32-16.4 s. The comparison leaves out ridx's index build (a cargo check with its driver that takes minutes on a large workspace the first time), while rust-analyzer's start-up analysis is counted. In the per-method matrix ridx was not faster everywhere: workspace symbol search, and on tokio go-to-definition and hover, had lower p50 latency on rust-analyzer.

**Why tier A:** First-party, but with the measurement script and raw JSONL results committed, the toolchain pinned (Rust 1.98.1, matching the rust-analyzer version), the CPU and OS stated, and corpus commits recorded for the per-method matrix.

## Use it when

- Many worktrees or agent sessions each run their own Rust language server and memory is the limit
- Large workspaces such as Bevy where rust-analyzer needs gigabytes and tens of seconds to become ready

## Skip it when

- You need rust-analyzer's assists, refactorings and full feature set; ridx answers fewer kinds of request
- You cannot afford the first index build (minutes on a large workspace) or need the rustc-dev toolchain component
- Workspace symbol search latency matters: rust-analyzer was faster in the matrix

## How it is fast

Instead of re-running name resolution, macro expansion and type inference in its own in-memory compiler, ridx has a rustc driver record definitions, references and types into a binary index during cargo check, memory-maps that index, and shares dependency indexes across projects and worktrees; unsaved edits are answered from an overlay and the edited crate is recompiled 250 ms after typing stops.

## What it costs

- Answers are as current as the last compile, with an overlay for unsaved edits
- Tied to a specific rustc version through the driver

## Problems with the evidence

- First-party; one session per server and repository on one machine
- ridx's index is built beforehand and not counted, while rust-analyzer's start-up analysis is
- ridx's memory includes mapped index pages the kernel can drop; rust-analyzer's is heap
- rust-analyzer answered 26-31 requests per repository with errors; answer agreement is measured separately
- The per-method latency matrix is from an earlier v0.2.0 run, not the 0.3.16 resource run

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | serde | 82 MB / 1.4 GB | 507 MB / 1.4 GB | 4.10 s / 7.18 s | 0.12 s / 3.32 s |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> | tokio | 225 MB / 3.2 GB | 225 MB / 3.3 GB | 2.58 s / 38.1 s | 0.41 s / 5.97 s |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> | rust-analyzer | 468 MB / 4.3 GB | 3.0 GB / 4.4 GB | 36.4 s / 57.5 s | 0.91 s / 5.53 s |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> | bevy | 940 MB / 10.8 GB | 7.4 GB / 11.0 GB | 72.8 s / 215.9 s | 1.42 s / 16.4 s |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> - ridx 0.3.16 and rust-analyzer 1.98.1, 2026-11-27; two runs on Linux 6.8, AMD Ryzen 9 7950X, 64 GB, the servers one after the other.
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> The same editor session against both servers: 40 files of each repository opened one by one
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> - **Not counted**: ridx answers from an index built beforehand (`ridx index`, a `cargo check` with the   ridx driver), which takes minutes on a large workspace the first time. rust-analyzer analyzes the   workspace each time it starts, and that time is in its numbers.
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> - **Memory**: ridx's figure includes index pages mapped from disk, which the kernel can drop under   pressure and read again. rust-analyzer's is its own heap.
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> - rust-analyzer replied with an error to 26–31 requests per repository, ridx to none
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/README.md)

> | Workspace symbol search | 177 / 123 / 0 | 4.53 ms | 10.59 ms | 178 / 122 / 0 | 922 µs | 1.09 ms |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/LSP_BENCHMARK_COMPARISON_REPORT.md)

> | Completion | 300 / 0 / 0 | 174 µs | 1.96 ms | 298 / 2 / 0 | 2.38 ms | 8.71 ms |
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/LSP_BENCHMARK_COMPARISON_REPORT.md)

> channel = "1.98.1"
>
> — [github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62…](https://github.com/alex09x/rust-intelligence/blob/53b4e804fcd08b43a9cd42a62ddd85441dee71be/rust-toolchain.toml)

> Not every kind of request was faster: on Bevy the median references and documentHighlight were quicker on rust-analyzer
>
> — [hackernoon.com/i-built-a-rust-language-server-that-uses-a-fraction-…](https://hackernoon.com/i-built-a-rust-language-server-that-uses-a-fraction-of-rust-analyzers-memory)

</details>
