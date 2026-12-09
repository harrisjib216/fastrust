# tsgolint-rust (Rust port of tsgolint)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Drop-in Rust port of oxlint's type-aware tsgolint backend on ts-rust; 1.3-2.7x faster than the Go original with less memory on real projects.

| | |
|---|---|
| **Beats** | oxc-project/tsgolint v7.0.2009 (Go, on typescript-go), the type-aware linter that oxlint spawns for --type-aware and --type-check; same rules, same 4 checkers |
| **Claimed result** | Median of 7 interleaved runs on a 12-core machine, Go vs Rust: h3 0.64 s vs 0.49 s (1.31x), hono 1.91 s vs 1.29 s (1.48x), hono with --type-check 2.70 s vs 1.21 s (2.23x), t3code contracts with --type-check 2.52 s vs 0.94 s (2.68x), Effect 3.77 s vs 2.54 s (1.48x); peak memory e.g. 2438 vs 1469 MB on t3code web chat; user CPU 26.0 s vs 10.3 s |
| **Workload** | Linting real TypeScript projects (TanStack Query, h3, hono, t3code, Effect) with all tsgolint rules, fixes and suggestions, some runs with --type-check; 63 to 516 files per project. |
| **Metric** | time (wall clock), peak memory |
| **Hardware** | 12-core machine (model not stated) |
| **Toolchain** | Rust 1.95.0 (rust-toolchain.toml); native build with jemalloc and fat LTO |
| **Last commit** | 2026-11-28 |
| **Platforms** | macOS (arm64, x64), Linux (arm64, x64, static), Windows (arm64, x64); a single-threaded wasm32-wasip1 build |
| **Install** | npm install tsgolint-rust, aliased as oxlint-tsgolint in package.json |
| **Links** | [repository](https://github.com/tunnckoCoreHQ/tsgolint-rust) · [benchmark](https://github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074eb479acd5be596d0f/README.md) |

## Verdict

On 9 real projects the port is 1.31x to 2.68x faster than the Go binary and peaks at roughly 30-50% less memory, with the largest wins when --type-check is on. Part of the gain comes from ts-rust, the Rust port of TypeScript 7 it runs on, rather than from the linter code alone.

**Why tier C:** First-party numbers with the method (median of 7 interleaved runs, all rules, fixes and suggestions) and projects named, but only "a 12-core machine" and no published benchmark script.

## Use it when

- Running oxlint with --type-aware or --type-check on medium and large TypeScript projects
- CI where both type errors and type-aware lint results are wanted from one pass

## Skip it when

- You need output identical to tsgolint: ts-rust tracks a newer TypeScript (7.1) and a few messages differ
- You depend on the officially supported oxlint-tsgolint package

## How it is fast

Each tsconfig becomes one ts-rust program with a checker per file group on its own thread; one checker pass gives both lint results and type errors, and results stream to oxlint while the run continues.

## What it costs

- Version skew: each release pins one tsgolint release and one ts-rust commit
- Another unofficial port to track alongside oxlint upgrades

## Problems with the evidence

- First-party benchmark on an unspecified 12-core machine, no benchmark script published
- The speedup mixes the linter port with ts-rust replacing typescript-go
- Third-party port: oxlint declares a peer dependency on oxlint-tsgolint, so it has to be aliased

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Lint with fixes and suggestions on real projects, all 60 rules, against the Go tsgolint on the same 12-core machine (median of 7 interleaved runs):
>
> — [github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074…](https://github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074eb479acd5be596d0f/README.md)

> | h3 | 177 | 0.64 s | 0.49 s | 1.31x | 349 / 243 MB | | hono | 312 | 1.91 s | 1.29 s | 1.48x | 811 / 498 MB | | hono, with `--type-check` | 312 | 2.70 s | 1.21 s | 2.23x | 1060 / 507 MB | | t3code contracts, with `--type-check` | 107 | 2.52 s | 0.94 s | 2.68x | 955 / 471 MB |
>
> — [github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074…](https://github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074eb479acd5be596d0f/README.md)

> | Effect (`packages/effect/src`) | 516 | 3.77 s | 2.54 s | 1.48x | 1411 / 863 MB | | t3code web chat | 224 | 5.13 s | 3.24 s | 1.58x | 2438 / 1469 MB |
>
> — [github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074…](https://github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074eb479acd5be596d0f/README.md)

> Both run the same 4 checkers, so tsgolint-rust also uses less CPU: 10.3 s against 26.0 s of user time on t3code web chat. The native build uses jemalloc and fat LTO.
>
> — [github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074…](https://github.com/tunnckoCoreHQ/tsgolint-rust/blob/4953b9c6f923bc4d760b074eb479acd5be596d0f/README.md)

</details>
