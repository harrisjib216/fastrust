# svelte-check-rs (Svelte type checker in Rust, sunset)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with TypeScript checking delegated to tsgo)` · `MIT` · 🔴 abandoned

> Rust reimplementation of svelte-check that was over 10x faster until upstream added native TypeScript 7 and incremental caching; the final gap of about 2x led its author to archive it.

| | |
|---|---|
| **Beats** | Official svelte-check 4.7.6, both as default (TypeScript 6.0.3) and with --tsgo --incremental (TypeScript 7.0.2 native), which upstream added after svelte-check-rs launched |
| **Claimed result** | Early versions: "more than ten times faster" (no published table). Final benchmark, median of 5 runs, Apple M4 Max: components-500 cold 1.284 s (svelte-check, TS6) / 0.896 s (TS7 + incremental) vs 0.413 s (2.2× vs TS7); warm 1.299 s / 0.350 s vs 0.156 s (2.3×); components-100 cold 0.679 s / 0.436 s vs 0.193 s (2.3×), warm 0.632 s / 0.241 s vs 0.090 s (2.7×). Careswitch Web, TS7 + incremental vs Rust: warm 3.140 s vs 2.204 s, with 436 errors / 3 warnings upstream against 2 errors / 551 warnings in Rust. |
| **Workload** | Generated Svelte 5 projects of 100 and 500 components plus as many TypeScript modules (typed props, runes, snippets) checked cold (checker cache removed), warm, and after a small TypeScript edit; separately a private SvelteKit monorepo with 626 .svelte and 2,340 .ts files. |
| **Metric** | wall time per check (s, median of 5) |
| **Hardware** | Apple M4 Max, 16 logical CPUs, 48 GiB RAM |
| **OS** | macOS 27.0 |
| **Toolchain** | Release build of svelte-check-rs 0.11.2 (Rust 1.95+); Node 24.20.0, Bun 1.4.0 |
| **Measured** | 2026-09-05 |
| **Last commit** | 2026-09-05 |
| **Platforms** | macOS, Linux and Windows through npm (no longer released) |
| **Install** | Not recommended: archived; use official svelte-check --tsgo --incremental |
| **Links** | [repository](https://github.com/pheuter/svelte-check-rs) · [documentation](https://svelte-check-rs.vercel.app/) · [benchmark](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md) |

## Verdict

Early versions were 'more than ten times faster' than svelte-check, by the author's account. The default caught up: svelte-check gained native TypeScript 7 checking and incremental caches, crediting this project. The final September 2026 benchmark leaves a 2.2x-2.7x gap on synthetic projects (e.g. 0.350 s vs 0.156 s warm) and about 1.4x on a real app with different diagnostics, and the author archived the project and recommends the official checker.

**Why tier A:** Public harness with pinned dependencies, raw samples, tool versions and hardware, with diagnostic probes checked before timing; the Rust side is a release build with Rust 1.95+ given only as a minimum.

## Use it when

- Not for new work: the project is archived; the remaining 2x applies only to repeated checks on large projects

## Skip it when

- Always for new projects: run official svelte-check with --tsgo --incremental
- You need diagnostics that match upstream; on a real application the two reported very different errors and warnings

## How it is fast

It parsed and transformed .svelte files to TypeScript in Rust and handed type checking to TypeScript's native Go compiler (tsgo) with its own incremental cache, where svelte-check originally ran the JavaScript TypeScript compiler on every run. Official svelte-check now does the same with --tsgo --incremental, leaving only the Svelte-to-TypeScript transformation and process start-up as the difference.

## What it costs

- No further fixes or releases; it will drift from Svelte, SvelteKit and TypeScript
- Rust-specific flags are not portable back to svelte-check

## Problems with the evidence

- The 'more than ten times faster' figure was against svelte-check before it adopted tsgo and incremental caches, and no table for it is preserved
- The public workloads are synthetic with repeated structure; the one real application had different diagnostic results, so its timings don't establish equivalent checking
- Upstream's --tsgo alone doesn't enable incremental caching; the fair comparison is --tsgo --incremental

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> | components-500 | Cold cache | 1.284 s | 0.896 s | 0.413 s | 2.2× |
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> | components-500 | Warm cache | 1.299 s | 0.350 s | 0.156 s | 2.3× |
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> | components-100 | Cold cache | 0.679 s | 0.436 s | 0.193 s | 2.3× |
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> | components-100 | Warm cache | 0.632 s | 0.241 s | 0.090 s | 2.7× |
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> | Careswitch Web | Warm cache | 3.140 s | 2.204 s |
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> Careswitch Web (private monorepo) has **different diagnostic results**: upstream TS7: **436 errors / 3 warnings**; Rust: **2 errors / 551 warnings**.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> Measured on September 5, 2026 with a release build of svelte-check-rs 0.11.2 (`0b6e0d5`), svelte-check 4.7.6 (npm's latest release on that date), TypeScript 6.0.3, and TypeScript 7.0.2 installed as `@typescript/native`.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> Machine: Apple M4 Max, 16 logical CPUs, 48 GiB RAM, macOS 27.0; Node 24.20.0, Bun 1.4.0.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> Median of 5 runs, measured 2026-09-05.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> The snapshot has 626 `.svelte` and 2,340 `.ts` files
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> Requires Rust 1.95+, Node, npm, Bun, and Python 3.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/benchmarks/README.md)

> On my own workloads, early versions made checks more than ten times faster.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/README.md)

> Official svelte-check now supports native TypeScript checking and incremental caching.
>
> — [github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407…](https://github.com/pheuter/svelte-check-rs/blob/134a25f7ab5e1f9ade9a79ad407633bc2a1e9dc1/README.md)

> svelte-check-rs is no longer maintained. Official svelte-check now offers native TypeScript checking and incremental caching, closing the gap that inspired this project.
>
> — [svelte-check-rs.vercel.app/](https://svelte-check-rs.vercel.app/)

</details>
