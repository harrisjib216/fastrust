# Oxlint (oxc's JavaScript/TypeScript linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust JavaScript/TypeScript linter from the oxc project; 60x-118x faster than single-threaded ESLint on VS Code in its own 2025 run, 17x per core, and 8x-12x with type-aware rules.

| | |
|---|---|
| **Beats** | ESLint 9.27.0 with @typescript-eslint 8.32.1, run single-threaded (its default); for type-aware rules, ESLint 9.39.1 with typescript-eslint against Oxlint 1.31.0 with oxlint-tsgolint 0.8.3 |
| **Claimed result** | hyperfine mean on VS Code's src with matching rule sets, Oxlint vs Oxlint --threads=1 vs ESLint v9: MacBook Pro M2 Max (12 cores) 499.6 ms vs 1.824 s vs 31.025 s (62.10 times faster); MacBook Air M3 (8 cores) 477.3 ms vs 1.616 s vs 28.682 s (60.09 times faster); MacBook Pro M4 Max 177.2 ms vs ESLint 20.957 s (118.25 times faster). Pinned to one thread, Oxlint is 17x faster on the M2 Max and 17.7x on the M3 (derived from page data). Type-aware rules on the M2 Max: Vue core 2.531 s vs 20.800 s (8.22 times faster), Sentry 4.448 s vs 55.070 s (12.38 times faster). Single rule (no-debugger) against Biome 1.9.4 on the M2 Max: 138.6 ms vs 377.2 ms (2.72 times faster). oxc.rs headline: 50x - 100x faster than ESLint depending on the number of CPU cores |
| **Workload** | Linting microsoft/vscode/src (shallow clone) with 61 equivalent rules in each tool (eslint:recommended-style correctness rules plus @typescript-eslint/no-unused-vars), ESLint on its default single thread; type-aware runs lint vuejs/core and getsentry/sentry with typescript-eslint's typed rules against Oxlint --type-aware (tsgolint, which uses typescript-go); Biome is compared with a single rule only |
| **Metric** | wall time (hyperfine mean, 1 warm-up run, non-zero exit codes ignored) |
| **Hardware** | MacBook Pro M2 Max, 12 cores (8 performance, 4 efficiency); also MacBook Air M3 (8 cores, 24 GB) and MacBook Pro M4 Max (64 GB) |
| **Toolchain** | oxlint 0.16.12, ESLint 9.27.0, @typescript-eslint 8.32.1, Biome 1.9.4 (pnpm lockfile, May 2025); type-aware run: oxlint 1.31.0, oxlint-tsgolint 0.8.3, ESLint 9.39.1, TypeScript 5.9.3 (December 2025) |
| **Measured** | 2025-05-28 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for Linux, macOS and Windows (x64 and arm64) through npm; the oxc_linter crate is published but internal |
| **Install** | npm install --save-dev oxlint (or npx oxlint); type-aware rules also need oxlint-tsgolint |
| **Links** | [repository](https://github.com/oxc-project/oxc) · [documentation](https://oxc.rs/docs/guide/usage/linter) · [benchmark](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md) |

## Verdict

oxc.rs says Oxlint is 50x-100x faster than ESLint. In oxc's own May 2025 run on VS Code's source with 61 matching rules, multi-threaded Oxlint 0.16.12 beat single-threaded ESLint 9.27.0 by 62x (M2 Max), 60x (M3 Air) and 118x (M4 Max), but Oxlint pinned to one thread was 17x to 18x faster, so most of the headline is cores against a one-thread default. With type-aware rules (December 2025) the gap was 8.2x on Vue core and 12.4x on Sentry. ESLint gained --concurrency in v9.34.0 (August 2025); the harness added that variant in July 2026 but no results for it are published.

**Why tier A:** Public hyperfine scripts, rule configs for both linters and a pnpm lockfile that pins oxlint 0.16.12, ESLint 9.27.0 and Biome 1.9.4 at the commit that added the numbers; the README names each machine. First-party: the repository belongs to the oxc project, and the OS is not stated.

## Use it when

- ESLint takes tens of seconds in CI or pre-commit on a large JavaScript/TypeScript repository and your rules are among the several hundred Oxlint implements
- As a fast first pass in front of ESLint, keeping ESLint only for plugins Oxlint lacks

## Skip it when

- You depend on ESLint plugins or custom rules Oxlint does not implement; its JS plugin support is newer and runs those rules in JavaScript
- The repository is small: ESLint's startup and a few hundred files finish in a couple of seconds either way

## How it is fast

Oxlint parses each file once with oxc's arena-allocated parser, builds semantic data (scopes, symbols, references) in Rust and runs every enabled rule over that, linting files in parallel on all cores. ESLint parses through @typescript-eslint/parser into an ESTree in JavaScript, runs rules as JavaScript visitors and, by default, uses one thread. The one-thread run isolates the per-file advantage (17x to 18x); the rest of the headline comes from using 8 to 16 cores. For type-aware rules both sides are bounded by type checking, which Oxlint delegates to tsgolint (typescript-go), so the gap narrows to 8x-12x.

## What it costs

- Fewer rules and plugins than ESLint's ecosystem; migrating means checking rule-by-rule coverage
- Type-aware linting needs the separate oxlint-tsgolint binary built on typescript-go

## Problems with the evidence

- First-party benchmark from the oxc project; the 50x-100x headline on oxc.rs dates from 2024 and the supporting VS Code numbers from May 2025
- ESLint ran on one thread against Oxlint on every core; ESLint 9.34.0 (August 2025) added --concurrency, which ESLint's announcement says gave early testers around 1.30x and up to 3.01x, and the harness has run that variant since July 2026 without publishing results
- The type-aware runs used ESLint 9.39.1, which has --concurrency, but ran it without the flag
- Biome is compared on one rule only (no-debugger), which mostly measures file walking and parsing
- No OS, Node.js version or ESLint cache settings are stated; hyperfine ignored non-zero exit codes, so both tools reported lint errors
- An independent migration (Unipos, February 2026, 2,400-file React Native app, M1 Pro) measured oxlint at 1.6 s against uncached ESLint at 22.8 s, but with JS plugins before optimization oxlint took 5.4 s, slower than ESLint with a warm cache (2.4 s)

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-09</summary>

> Oxlint is 50x - 100x faster than ESLint depending on the number of CPU cores.
>
> — [oxc.rs/docs/guide/benchmarks](https://oxc.rs/docs/guide/benchmarks)

> ### MacBook Pro M2 Max 12 Cores (8 performance and 4 efficiency)  ``` Benchmark 1: oxc   Time (mean ± σ):     499.6 ms ±   9.0 ms    [User: 2485.7 ms, System: 165.2 ms]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

> Benchmark 2: oxc-single-thread   Time (mean ± σ):      1.824 s ±  0.035 s    [User: 2.079 s, System: 0.134 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

> Benchmark 3: eslint   Time (mean ± σ):     31.025 s ±  0.744 s    [User: 48.279 s, System: 2.224 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>    62.10 ± 1.86 times faster than eslint
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     177.2 ms ±   9.7 ms    [User: 1428.0 ms, System: 125.4 ms]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     20.957 s ±  0.377 s    [User: 33.216 s, System: 1.722 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   118.25 ± 6.78 times faster than eslint
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     477.3 ms ±  12.8 ms    [User: 2370.8 ms, System: 152.6 ms]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):      1.616 s ±  0.013 s    [User: 1.848 s, System: 0.111 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     28.682 s ±  0.303 s    [User: 45.572 s, System: 1.748 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>    60.09 ± 1.73 times faster than eslint
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):      2.531 s ±  0.055 s    [User: 4.919 s, System: 0.588 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     20.800 s ±  0.130 s    [User: 26.686 s, System: 3.096 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>     8.22 ± 0.19 times faster than eslint
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):      4.448 s ±  0.076 s    [User: 11.435 s, System: 2.521 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   Time (mean ± σ):     55.070 s ±  0.766 s    [User: 84.407 s, System: 9.776 s]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>    12.38 ± 0.27 times faster than eslint
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

> Benchmark 1: oxc   Time (mean ± σ):     138.6 ms ±   2.1 ms    [User: 673.9 ms, System: 163.2 ms]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

> Benchmark 2: biome   Time (mean ± σ):     377.2 ms ±   6.3 ms    [User: 2827.2 ms, System: 340.6 ms]
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>     2.72 ± 0.06 times faster than biome
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/README.md)

>   -n eslint-concurrency "${ESLINT} --concurrency=auto"
>
> — [github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c7…](https://github.com/oxc-project/bench-javascript-linter/blob/66341be98fd22c798c9409833d4e1777d37c3265/bench-vscode/bench.sh)

>       eslint:         specifier: ^9.27.0         version: 9.27.0       oxlint:         specifier: ^0.16.12         version: 0.16.12
>
> — [github.com/oxc-project/bench-javascript-linter/blob/46d95bf123c1f1e…](https://github.com/oxc-project/bench-javascript-linter/blob/46d95bf123c1f1e5c346ae464b511d797582d307/pnpm-lock.yaml)

>       '@biomejs/biome':         specifier: ^1.9.4         version: 1.9.4
>
> — [github.com/oxc-project/bench-javascript-linter/blob/46d95bf123c1f1e…](https://github.com/oxc-project/bench-javascript-linter/blob/46d95bf123c1f1e5c346ae464b511d797582d307/pnpm-lock.yaml)

>       eslint:         specifier: ^9.39.1         version: 9.39.1       oxlint:         specifier: ^1.30.0         version: 1.31.0(oxlint-tsgolint@0.8.3)
>
> — [github.com/oxc-project/bench-javascript-linter/blob/069f74ea4169d44…](https://github.com/oxc-project/bench-javascript-linter/blob/069f74ea4169d445c81b875e3947b3bc4c041854/pnpm-lock.yaml)

> Our early testers have seen a speedup of around 1.30x as a starting point, while one even reported a 3.01x improvement .
>
> — [eslint.org/blog/2025/08/multithread-linting/](https://eslint.org/blog/2025/08/multithread-linting/)

> 計測環境: MacBook Pro (Apple M1 Pro / 32GB RAM) / Node.js v24.12.0 / oxlint v1.50.0 / oxfmt v0.35.0 / oxlint-tsgolint v0.15.0
>
> — [zenn.dev/unipos/articles/react-native-oxlint-oxfmt-migration](https://zenn.dev/unipos/articles/react-native-oxlint-oxfmt-migration)

> oxlint JS Plugins最適化後 1.6s 1.6s 1.6s 1.6s oxlint --type-aware 4.8s 3.2s 3.1s 3.7s oxlint JS Plugins最適化前 6.0s 5.1s 5.3s 5.4s ESLint キャッシュなし 22.1s 23.4s 22.8s 22.8s ESLint キャッシュあり（2回目以降） - 2.6s 2.2s 2.4s
>
> — [zenn.dev/unipos/articles/react-native-oxlint-oxfmt-migration](https://zenn.dev/unipos/articles/react-native-oxlint-oxfmt-migration)

</details>
