# oxyaml (YAML language server, against yaml-language-server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Native YAML language server and checker that takes yaml-language-server's settings and schemas; edits on a 50,000-line file get diagnostics in 2.6 ms vs 1,040 ms.

| | |
|---|---|
| **Beats** | yaml-language-server 2.0.0 on Node.js 24 (the engine behind Red Hat's YAML extension), with its default 200 ms validation delay |
| **Claimed result** | Median of 5 sessions, GitHub Actions (AMD EPYC 9V74, 4 threads): 50,000-line file edit → diagnostics 2.6 ms vs 1,040 ms, warm open 103 ms vs 1,064 ms, completion 1 ms vs 81.1 ms, peak RSS 91.4 MB vs 1,345 MB; 500-line file edit 0.3 ms vs 214 ms, startup 2.6 ms vs 230 ms. README headline: up to 400× faster edits with 15× less memory |
| **Workload** | LSP sessions on generated multi-document YAML files of 500 lines (20 Kubernetes Deployments) and 50,000 lines (2,000 Deployments) validated against a pinned Kubernetes v1.33 Deployment schema; ten alternating valid and invalid edits |
| **Metric** | latency from request to diagnostics or response (median of 5 sessions), peak RSS (VmHWM) |
| **Hardware** | GitHub Actions ubuntu-latest runner, AMD EPYC 9V74 (4 threads) |
| **OS** | Linux |
| **Toolchain** | Rust 1.100.1 (rust-toolchain.toml), release build; Node.js 24.22.3; yaml-language-server 2.0.0 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Prebuilt for Linux, macOS and Windows on x86-64 and ARM64; VS Code, Open VSX, Neovim, Helix, Sublime, Emacs and Zed setups; npm, PyPI and Docker distributions |
| **Install** | cargo install --locked oxyaml |
| **Links** | [repository](https://github.com/marwanvx/oxyaml) · [documentation](https://docs.rs/oxyaml) · [benchmark](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md) |

## Verdict

Over LSP with the same Kubernetes schema, an edit on a 50,000-line file produced diagnostics in 2.6 ms against 1,040 ms (400x), and a warm open in 103 ms against 1,064 ms, with 15x less peak memory. yaml-language-server's 200 ms validation delay is inside its numbers; it explains nearly all of the small-file gap (0.3 ms vs 214 ms), but even after subtracting it the big-file edit is about 320x faster (derived from page data).

**Why tier A:** First-party, but the LSP driver, input generator and budgets are in the repository and run in a CI workflow; the runner CPU, Node.js, yaml-language-server version and pinned Rust toolchain (1.100.1) are stated, and both servers get the same files and schema.

## Use it when

- Large Kubernetes, Helm or CI YAML files where yaml-language-server lags or uses gigabytes of memory
- Editors or CI where you want the same schema checks without Node.js

## Skip it when

- You rely on yaml-language-server behaviour the project lists as different in docs/DIFFERENCES.md
- Small files where 200 ms of debounce is not noticeable to you

## How it is fast

A native binary with no Node.js start-up, a compiled and cached JSON Schema, incremental re-validation of the edited document, and no debounce timer before diagnostics. yaml-language-server waits 200 ms after each change by default and re-validates the whole multi-document file in JavaScript.

## What it costs

- A reimplementation of yaml-language-server's features that must follow its settings and schema behaviour

## Problems with the evidence

- yaml-language-server's 200 ms validationDelayMs is included in its times; most of the small-file gap is that delay
- First-party benchmark on generated Kubernetes files; one schema
- Young project (first release December 2026), single author

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> drop-in replacement for yaml-language-server (the engine behind Red Hat's YAML extension): same settings, same schemas, no Node.js, and up to 400× faster edits with 15× less memory on large files.
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/README.md)

> Measured 2026-12-04 on GitHub Actions ubuntu-latest, linux x64, AMD EPYC 9V74 80-Core Processor (4 threads), Node.js 24.22.3, yaml-language-server 2.0.0; oxyaml release build.
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md)

> yaml-language-server validates 200 ms after an open or edit (`validationDelayMs`), which is included because an editor waits for it too.
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md)

> | Startup | **2.6 ms** | 230 ms | **2.8 ms** | 232 ms | | Warm open → diagnostics | **1.7 ms** | 217 ms | **103 ms** | 1,064 ms | | Edit → diagnostics | **0.3 ms** | 214 ms | **2.6 ms** | 1,040 ms | | Completion | **0.6 ms** | 9.5 ms | **1 ms** | 81.1 ms | | Hover | **0.3 ms** | 1.2 ms | **0.3 ms** | 1.7 ms | | Peak RSS | **16.6 MB** | 123 MB | **91.4 MB** | 1,345 MB |
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md)

> Small: 500 lines, 20 Deployments. Big: 50,000 lines, 2,000 Deployments in one multi-document file.
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md)

> `gate.mjs` runs five fresh sessions per file and reports medians.
>
> — [github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3…](https://github.com/marwanvx/oxyaml/blob/2431a009bf3aa4c61f04c88a1a8a58144b3ccb04/docs/benchmarks.md)

</details>
