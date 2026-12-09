# tre (tomarrell; tree alternative)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR GPL-3.0` · 🔴 abandoned

> A 2018 tree alternative billed as fast whose own benchmark shows it about 1.27x slower than tree.

| | |
|---|---|
| **Beats** | tree, the Unix directory listing tool |
| **Claimed result** | tree ~ -L 4 276.7 ms vs tre ~ -l 4 352.1 ms (tre about 1.27x slower, derived from page data) |
| **Workload** | Listing the home directory to depth 4, 4 warmup runs |
| **Metric** | time (hyperfine mean) |
| **Toolchain** | Hyperfine 1.2.0 |
| **Measured** | 2018-09 |
| **Last commit** | 2018-11-02 |
| **Platforms** | Unix-like |
| **Install** | cargo install tre |
| **Links** | [repository](https://github.com/tomarrell/tre) · [documentation](https://crates.io/crates/tre) · [benchmark](https://github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8ca8f/README.md) |

## Verdict

The crate is described as 'a simple, fast and interactive alternative to tree', but its own hyperfine benchmark shows it slower: 352.1 ms vs 276.7 ms for tree on the same directory to depth 4 (about 1.27x slower), even though tre skips hidden directories and gitignored paths by default. Not to be confused with the later, unrelated tre-command crate.

**Why tier C:** First-party hyperfine runs with warmup, commands shown; no machine, OS or versions.

## Skip it when

- You want a faster tree: the README's own numbers show tree ahead
- You need a maintained tool: no commits since 2018

## How it is fast

It isn't, per its README: it walks with the ignore crate (parsing .gitignore files) and colorizes output, which costs more than tree's plain readdir walk.

## What it costs

- gitignore parsing and colors add per-directory work

## Problems with the evidence

- Single unnamed machine
- Outputs differ (tre hides hidden and ignored entries), which should have favored tre

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> A simple, fast and interactive alternative to 'tree.'
>
> — [github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8c…](https://github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8ca8f/README.md)

> Benchmark #1: tree ~ -L 4    Time (mean ± σ):     276.7 ms ±   7.4 ms    [User: 172.6 ms, System: 100.8 ms]
>
> — [github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8c…](https://github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8ca8f/README.md)

> Benchmark #1: tre ~ -l 4    Time (mean ± σ):     352.1 ms ±   6.7 ms    [User: 197.8 ms, System: 150.9 ms]
>
> — [github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8c…](https://github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8ca8f/README.md)

> Benchmarks run using Hyperfine `1.2.0` with 4 warmup runs before any recorded runs to warm the cache.
>
> — [github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8c…](https://github.com/tomarrell/tre/blob/620699f95d09460f903778bb1f571d8b70f8ca8f/README.md)

</details>
