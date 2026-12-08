# oxc_resolver (Node.js module resolution)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of webpack's enhanced-resolve; its synchronous call ran 7.6x faster than enhanced-resolve in oxc's current CI run, down from the 30x still quoted, and its async API was slower.

| | |
|---|---|
| **Beats** | webpack's enhanced-resolve 5.25.1 (JavaScript) with a CachedInputFileSystem, the resolver oxc_resolver ports |
| **Claimed result** | vitest bench on GitHub Actions ubuntu-latest, oxc-resolver 11.24.2 vs enhanced-resolve 5.25.1, oxc-resolver sync is 7.60x faster than enhanced-resolve async, 5.91x faster than enhanced-resolve Promise.all, 5.70x faster than oxc-resolver async Promise.all and 19.99x faster than oxc-resolver async; so oxc-resolver async is 2.6x slower than enhanced-resolve async and oxc-resolver async Promise.all 1.04x faster than enhanced-resolve Promise.all (derived from page data). Earlier run with enhanced-resolve 5.18.3 and oxc-resolver 11.13.1: sync 30.13x faster than enhanced-resolve async, 15.19x faster than oxc-resolver async |
| **Workload** | Resolving four specifiers (a relative file, two packages and a package subpath export) from the benchmark's directory with caches already warm, each API called in sequence or with Promise.all |
| **Metric** | time (relative, vitest bench summary) |
| **Hardware** | GitHub Actions ubuntu-latest runner (CPU not stated) |
| **OS** | Linux (ubuntu-latest) |
| **Toolchain** | Node.js; prebuilt oxc-resolver NAPI binary |
| **Measured** | 2026-09-20 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target with a filesystem; also npm (NAPI) and WASI builds |
| **Install** | cargo add oxc_resolver |
| **Links** | [repository](https://github.com/oxc-project/oxc-resolver) · [documentation](https://docs.rs/oxc_resolver) · [benchmark](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/README.md) |

## Verdict

oxc.rs still says oxc-resolver is 30x faster than enhanced-resolve, from a November 2025 run against enhanced-resolve 5.18.3. The project's current CI run (September 2026, enhanced-resolve 5.25.1) headlines 8x, and that figure compares oxc-resolver's synchronous call with enhanced-resolve's callback API: oxc-resolver's own async API was 2.6x slower than enhanced-resolve's in the same run, and with Promise.all the two async APIs were within 4% (derived from page data). The speed-up is real only for the synchronous path, and the gap has narrowed as enhanced-resolve got faster.

**Why tier C:** First-party benchmark in the oxc organisation; vitest bench code and lockfile are public and results are written by CI on GitHub Actions ubuntu-latest, but the CPU is not stated and the workload is four warm-cache requests.

## Use it when

- Resolving imports inside Rust tooling (bundlers, linters, test runners) that needs enhanced-resolve's semantics: exports and imports fields, aliases, tsconfig paths
- Calling from Node.js synchronously, where it was 5.9x to 7.6x faster than enhanced-resolve in the current run

## Skip it when

- Your Node.js code awaits each resolution one at a time: oxc-resolver's async API was 2.6x slower than enhanced-resolve's in the same run
- You depend on enhanced-resolve plugins, which the port does not run

## How it is fast

Resolution runs in native code with concurrent caches (DashMap) for directory entries, package.json files and tsconfig files, so repeated lookups are hash-map hits. In the Node.js package, the sync call avoids the cost of crossing back into JavaScript through a promise, which is where its lead comes from: the async binding pays for scheduling work on a thread pool and resolving a promise for every call.

## What it costs

- Not a drop-in for enhanced-resolve's plugin API
- Memory for its caches, which live as long as the resolver

## Problems with the evidence

- First-party benchmark; the README headline compares the sync API of one library against the callback API of the other
- Four requests with warm caches: cold resolution, large dependency graphs and filesystem cost are not measured
- The 30x on oxc.rs comes from a November 2025 run against enhanced-resolve 5.18.3; the README has been regenerated many times since and fell to 8x by July 2026
- Measured through the Node.js binding, not the Rust crate directly

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> `oxc-resolver` is 8x faster than webpack's `enhanced-resolve`.
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/README.md)

> oxc-resolver sync - src/index.bench.mjs > bench     1.11x faster than oxc-resolver sync Promise.all     5.70x faster than oxc-resolver async Promise.all     5.91x faster than enhanced-resolve Promise.all     7.60x faster than enhanced-resolve async     19.99x faster than oxc-resolver async
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/README.md)

> enhanced-resolve@5.25.1:
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/pnpm-lock.yaml)

> oxc-resolver@11.24.2:
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/pnpm-lock.yaml)

> const enhancedResolver = enhancedResolve.ResolverFactory.createResolver({   fileSystem: new enhancedResolve.CachedInputFileSystem(fs, 4000), });
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/src/index.bench.mjs)

> const data = ["./src/index.bench.mjs", "oxc-resolver", "enhanced-resolve", "vitest/node"];
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/src/index.bench.mjs)

> runs-on: ubuntu-latest
>
> — [github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b…](https://github.com/oxc-project/bench-resolver/blob/3cce0f3ba8f83532c5d7983b5f894cd0dc083fc6/.github/workflows/ci.yml)

> `oxc-resolver` is 30x faster than webpack's `enhanced-resolve`.
>
> — [github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14…](https://github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14ebe4bc94b1264efc/README.md)

> 15.19x faster than oxc-resolver async     22.18x faster than enhanced-resolve Promise.all     30.13x faster than enhanced-resolve async
>
> — [github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14…](https://github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14ebe4bc94b1264efc/README.md)

> enhanced-resolve@5.18.3:
>
> — [github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14…](https://github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14ebe4bc94b1264efc/pnpm-lock.yaml)

> oxc-resolver@11.13.1:
>
> — [github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14…](https://github.com/oxc-project/bench-resolver/blob/6cfc13812dd2adbb054ace14ebe4bc94b1264efc/pnpm-lock.yaml)

> oxc-resolver is 30x faster than webpack's
>
> — [oxc.rs/docs/guide/benchmarks](https://oxc.rs/docs/guide/benchmarks)

</details>
