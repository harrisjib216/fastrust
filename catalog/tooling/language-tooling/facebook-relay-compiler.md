# Relay compiler (Meta's Rust rewrite of the GraphQL compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Relay's GraphQL compiler rewritten from JavaScript to Rust: nearly 5x faster on average and 7x at p95 on Meta's codebase.

| | |
|---|---|
| **Beats** | Relay's previous compiler, written in JavaScript on Node.js (relay-compiler before v13) |
| **Claimed result** | "initial internal benchmarks indicated that the compiler performed nearly 5x better on average, and nearly 7x better at p95" |
| **Workload** | Compiling GraphQL fragments and queries embedded in Meta's JavaScript codebase (the new facebook.com) into generated artifacts |
| **Metric** | time (compile time) |
| **Measured** | 2021-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for Windows, Linux and macOS distributed via npm |
| **Install** | npm install --save-dev relay-compiler (v13+ ships the Rust binary) |
| **Links** | [repository](https://github.com/facebook/relay) · [documentation](https://relay.dev/docs/guides/compiler/) · [benchmark](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/) |

## Verdict

Meta's internal benchmarks had the Rust compiler nearly 5x faster on average and nearly 7x faster at p95 than the incremental, memoized JavaScript compiler it replaced, on a codebase large enough that the JS version could not keep up. The gain is credible, and the team names the mechanism (shared-memory multithreading that Node.js lacks), but the numbers are internal, from 2020-2021, and come with no data.

**Why tier C:** First-party release post on the project blog; "initial internal benchmarks" on Meta's codebase with no published inputs, hardware or methodology.

## Use it when

- Any Relay project from v13 on, since it is the only supported compiler; the gain grows with the number of GraphQL documents

## Skip it when

- You expect large wins on a small project: the benchmark is a codebase the size of facebook.com

## How it is fast

The Rust compiler shares the large schema and document data structures across threads and runs transforms in parallel, which Node.js could only approximate with message-passing workers. The JS compiler had already been made incremental and memoized, so the remaining gap is mostly parallelism and lower per-node overhead.

## What it costs

- Ships as a platform-specific native binary inside the npm package rather than as JavaScript, so unsupported platforms need a Rust build

## Problems with the evidence

- Internal 2020-2021 benchmarks on Meta's code only, with no published data
- The rewrite also added features (better errors, watch mode, TypeScript extraction), so it is not a line-for-line port

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Initial internal benchmarks indicated that the compiler performed nearly 5x better on average, and nearly 7x better at P95
>
> — [relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/)

> December 8, 2021
>
> — [relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/)

> We chose Rust because it is fast, memory-safe, and makes it easy to safely share large data structures across threads
>
> — [relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/)

> The biggest challenge was that NodeJS does not support multithreaded programs with shared memory
>
> — [relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/)

> We had made the compiler incremental. In response to a change, it only recompiled the dependencies that were affected by that change
>
> — [relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/](https://relay.dev/blog/2021/12/08/introducing-the-new-relay-compiler/)

> The Relay compiler was previously written in JavaScript and was re-written in Rust for several benefits including:
>
> — [github.com/facebook/relay/blob/eaa7a9e5fbaaf99f56bb45120385ea042517…](https://github.com/facebook/relay/blob/eaa7a9e5fbaaf99f56bb45120385ea0425175cf4/compiler/README.md)

> Pre-built binaries for all platforms (Windows, Linux, macOS) distributed via npm, so no Rust compilation should be needed for the typical workflow.
>
> — [github.com/facebook/relay/blob/eaa7a9e5fbaaf99f56bb45120385ea042517…](https://github.com/facebook/relay/blob/eaa7a9e5fbaaf99f56bb45120385ea0425175cf4/compiler/README.md)

</details>
