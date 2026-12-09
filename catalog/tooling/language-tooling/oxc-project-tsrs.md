# tsrs (TypeScript compiler ported to Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of the TypeScript 7 compiler; it type-checks 1.8x to 4.2x faster than TypeScript 7.1 beta by default (up to 6.6x with --fast) with about half the memory.

| | |
|---|---|
| **Beats** | TypeScript 7.1 beta (the Go-native tsc, @typescript/typescript-darwin-arm64) with default settings; the launch post compared against TypeScript 7.0 |
| **Claimed result** | Launch post: "up to 8x faster and uses ~70% less memory compared to TypeScript 7.0". Repository results (2026-10-28), TypeScript 7.1 beta vs tsrs vs tsrs --fast wall time: t3code-server 7.20 s vs 1.73 s vs 1.19 s (4.17x and 6.05x faster), vscode 5.27 s vs 2.01 s vs 0.91 s (2.63x and 5.80x), mikro-orm 4.63 s vs 1.38 s vs 0.70 s (3.36x and 6.62x), smallest project Compiler 0.16 s vs 0.09 s (1.77x and 1.71x). Peak memory: vscode 5.46 GiB vs 2.36 GiB (2.32x less) |
| **Workload** | tsc -p <project> --noEmit --incremental false on 19 pinned open-source TypeScript projects (vscode, t3code, mikro-orm, Next.js, webpack and others); medians of 10 interleaved runs (5 for TypeScript) after a cache-warming run |
| **Metric** | wall time and peak memory |
| **Hardware** | Apple M3 Max (14 cores, 36 GB) |
| **OS** | macOS (Darwin arm64) |
| **Toolchain** | npm release binaries: TypeScript 7.1.0-beta and tsrs 0.20.1-ts7.1.0-beta; Hyperfine 2.0.0 |
| **Measured** | 2026-10-28 |
| **Last commit** | 2026-12-08 |
| **Platforms** | npm binaries for macOS, Linux and Windows; also builds to WebAssembly |
| **Install** | pnpm add -D tsrs |
| **Links** | [repository](https://github.com/oxc-project/tsrs) · [documentation](https://blog.cloudflare.com/typescript-rust-port/) · [benchmark](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md) |

## Verdict

On 19 pinned projects, tsrs in its default mode type-checked 1.77x to 4.17x faster than TypeScript 7.1 beta with 1.8x to 2.6x less peak memory and identical diagnostics; with --fast it was 1.71x to 6.62x faster. The launch post's "up to 8x" was against TypeScript 7.0, which 7.1 already beats by up to 2.5x.

**Why tier A:** First-party, but the harness (bench/*.mjs), pinned project list and generated results are in the repository, with hyperfine, run counts, machine (Apple M3 Max) and exact binary versions stated.

## Use it when

- Type-checking (tsc --noEmit) is a slow step in CI or local builds of a large TypeScript project
- You want type-aware Oxlint rules backed by a faster checker

## Skip it when

- You need features the port does not cover yet (the README lists LSP and conformance work as in progress)
- You depend on exact behaviour of a TypeScript release tsrs has not caught up with; it tracks TypeScript versions with its own patch numbers

## How it is fast

A faithful port of the Go compiler's checker into Rust with arena-friendly data layouts, caches and memory optimizations, and more aggressive parallel checking in --fast mode, which uses more memory to start more checkers.

## What it costs

- A second implementation to keep in step with each TypeScript release
- --fast trades extra memory for speed on some projects

## Problems with the evidence

- The launch post's "up to 8x" compared against TypeScript 7.0; TypeScript 7.1 beta is already up to 2.5x faster than 7.0, partly from optimizations upstreamed from tsrs
- One machine (Apple M3 Max); default settings let each compiler pick its own checker count
- First-party benchmark by the port's maintainers, though the post says it was set up with the TypeScript team

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Early benchmarks of our Rust port of TypeScript are promising: tsrs is up to 8x faster and uses ~70% less memory compared to TypeScript 7.0 when using the same number of type check workers:
>
> — [blog.cloudflare.com/typescript-rust-port/](https://blog.cloudflare.com/typescript-rust-port/)

> making TypeScript 7.1 beta up to 2.5x faster than TypeScript 7.0.
>
> — [blog.cloudflare.com/typescript-rust-port/](https://blog.cloudflare.com/typescript-rust-port/)

> npm release binaries, measured 2026-10-28: TypeScript 7.1.0-beta (`@typescript/typescript-darwin-arm64`) and tsrs 0.20.1-ts7.1.0-beta (`@tsrs/darwin-arm64`)
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

> Each command is `-p <project> --noEmit --incremental false --pretty false`, plus `--fast` for tsrs --fast, on an Apple M3 Max (14 cores, 36 GB, Darwin arm64).
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

> | t3code-server | 7.20 s | 1.73 s | 1.19 s | 4.17x faster | 6.05x faster | | vscode | 5.27 s | 2.01 s | 0.91 s | 2.63x faster | 5.80x faster | | mikro-orm | 4.63 s | 1.38 s | 0.70 s | 3.36x faster | 6.62x faster |
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

> | Compiler | 0.16 s | 0.09 s | 0.09 s | 1.77x faster | 1.71x faster |
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

> | vscode | 5.46 GiB | 2.36 GiB | 1.99 GiB | 2.32x less | 2.75x less |
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

> TypeScript, tsrs and tsrs --fast report identical diagnostics (file, position and code) for every project.
>
> — [github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232…](https://github.com/oxc-project/tsrs/blob/3ce815c38ce93a1749422cf84d0d0b3232d44a7e/bench/RESULTS.md)

</details>
