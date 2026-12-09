# GaleforceCSS (@coralogix/galeforcecss)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust Tailwind v3-compatible compiler: 7.5x faster than Tailwind v3 warm, 23x on cold CLI builds that include Node.js startup; v4 not compared.

| | |
|---|---|
| **Beats** | Tailwind CSS v3 (tailwindcss@3.4.19, JavaScript on PostCSS) |
| **Claimed result** | horizon-tailwind-react, 2,551 candidates: cold build 246 ms vs 10 ms (23x); warm import 15 ms vs 2 ms (7.5x); pure compute 1.2 ms |
| **Workload** | Compile Tailwind v3 utilities for one open-source React project (2,551 candidates to 706 rules), cold CLI and warm in-process |
| **Metric** | wall time (ms) |
| **Toolchain** | tailwindcss 3.4.19 as the oracle; GaleforceCSS CLI with mimalloc |
| **Last commit** | 2026-11-05 |
| **Platforms** | Native binaries for macOS (x64, arm64), Linux (x64, arm64 glibc) and Windows x64; Vite plugin |
| **Install** | npm install @coralogix/galeforcecss |
| **Links** | [repository](https://github.com/coralogix/galeforce-css) · [documentation](https://www.npmjs.com/package/@coralogix/galeforcecss) · [benchmark](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/docs/guide/performance.md) |

## Verdict

On one real project (2,551 candidates) the CLI builds in 10 ms against 246 ms for the Tailwind v3 CLI, but that 23x includes starting Node.js and loading PostCSS for Tailwind against a native binary. With both warm the gap is 15 ms vs 2 ms (7.5x). No machine is named, and Tailwind v4, whose engine already moved hot paths to Rust, is not compared.

**Why tier C:** First-party numbers with a benchmark command in the repository; no hardware, OS, Node.js version, run count or date.

## Use it when

- You are staying on Tailwind v3 configs and plugins and want faster builds and HMR
- You need output that matches Tailwind v3.4.19 exactly

## Skip it when

- You can move to Tailwind v4, which has its own Rust engine
- You rely on third-party plugins that use deep PostCSS internals

## How it is fast

Candidate matching and rule emission run natively with a cached default theme, prefix-indexed utility lookup and Rayon over candidates; the CLI avoids Node.js and PostCSS startup entirely. A JS-side runner records plugin calls and feeds them to the Rust compiler.

## What it costs

- Native binaries per platform
- Plugin support goes through a recording shim

## Problems with the evidence

- The 23x cold figure includes Node.js process start for Tailwind
- One project and one synthetic smoke test; no machine stated
- Not an official Tailwind Labs project

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Cold build | 246 ms | 10 ms | **23x** | | Warm import | 15 ms | 2 ms | **7.5x** |
>
> — [github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d45426884…](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/docs/guide/performance.md)

> **horizon-tailwind-react** (2,551 candidates → 706 rules):
>
> — [github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d45426884…](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/docs/guide/performance.md)

> The compile loop — no spawn, no I/O — runs in **1.24 ms** on the real corpus.
>
> — [github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d45426884…](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/docs/guide/performance.md)

> Pure compute (no I/O): 1.2 ms on the full corpus. Per-candidate: ~0.4 µs.
>
> — [github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d45426884…](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/README.md)

> port of Tailwind CSS v3, pinned to `tailwindcss@3.4.19` as the conformance
>
> — [github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d45426884…](https://github.com/coralogix/galeforce-css/blob/8765c8843d4306d0c9d454268844acf9c9e5f69f/README.md)

</details>
