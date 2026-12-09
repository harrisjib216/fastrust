# Oxc Angular Compiler (Angular template compiler in Rust, Vite plugin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (Oxc) with NAPI-RS bindings and a TypeScript Vite plugin` · `MIT` · 🟢 active

> Experimental Rust Angular compiler for Vite: 20.7x faster than a Webpack build of Bitwarden and 6.4x faster than the Angular CLI on another app, but it skips template type-checking.

| | |
|---|---|
| **Beats** | Bitwarden's existing production build with Webpack and @ngtools/webpack (the README benchmark); the Angular CLI's own build for Super Productivity in the announcement |
| **Claimed result** | Bitwarden web vault, cold production build, Apple M3 Max: Vite + Oxc Angular Compiler 4.55s vs Webpack + @ngtools/webpack 1m 34.2s (20.7x). Announcement: "6.4x faster than Angular CLI on Super Productivity" and "20.7x faster than Webpack + @ngtools/webpack on Bitwarden". |
| **Workload** | Cold production build of the Bitwarden web vault (bitwarden/clients), 3 iterations averaged; for the 6.4x, a build of Super Productivity with the Angular CLI (no further detail). |
| **Metric** | build time (s) |
| **Hardware** | Apple M3 Max (16 cores, 128 GB RAM) |
| **OS** | macOS |
| **Toolchain** | Rust 1.100.1 (rust-toolchain.toml); Node.js 22.22.0 |
| **Measured** | 2026-04-10 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js through the @oxc-angular/vite npm package |
| **Install** | npm install @oxc-angular/vite and add angular() to vite.config.ts |
| **Links** | [repository](https://github.com/voidzero-dev/oxc-angular-compiler) · [documentation](https://voidzero.dev/posts/oxc-angular-compiler) · [benchmark](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/README.md) |

## Verdict

The 20.7x (4.55 s vs 1m 34.2s on Bitwarden) is measured against Webpack with @ngtools/webpack, not the esbuild-based application builder that the Angular CLI has used by default since v17; against the Angular CLI the announcement reports 6.4x on another app with no times or setup. VoidZero also says the compiler skips template type-checking and Angular's cross-file optimizations, which are a large part of what the official build spends time on, and calls the project an unmaintained research experiment.

**Why tier A:** Benchmark script in the repository, hardware and Node version stated, Rust toolchain pinned by rust-toolchain.toml (1.100.1); first-party, three iterations averaged.

## Use it when

- You experiment with Vite-based production builds of Angular apps and run type checking separately (for example ngc or tsc --noEmit in CI)
- You want a reference implementation of Angular single-file compilation in Rust

## Skip it when

- You need template type-checking or Angular's cross-file optimizations in the build
- You need a maintained, supported compiler: it is an experiment its authors don't plan to maintain
- You already use the Angular CLI's esbuild-based application builder; the large ratio was measured against Webpack

## How it is fast

Angular's compiler turns templates into TypeScript and runs the TypeScript compiler with full semantic analysis to emit JavaScript, so it can't skip type checking. The Oxc compiler parses and transforms templates and TypeScript per file in Rust (arena allocation, Oxc's parser and transformer) and lets Vite/Rolldown bundle, without consulting TypeScript's checker or doing cross-file optimization.

## What it costs

- Type errors in templates reach the build output unless checked separately
- Built with AI coding agents as a research project, with semantic equivalence checked on real projects but no long-term maintenance

## Problems with the evidence

- The headline baseline is Webpack + @ngtools/webpack, a build system the Angular CLI replaced as the default for new apps in v17
- The 6.4x Angular CLI comparison has no times, versions or hardware
- Not equivalent work: no template type-checking and no cross-file optimizations

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | Vite + OXC Angular Compiler  | **4.55s** | **20.7x** |
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/README.md)

> | Webpack + `@ngtools/webpack` | 1m 34.2s  | baseline  |
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/README.md)

> Measured on Apple M3 Max (16 cores, 128 GB RAM), Node.js 22.22.0, 3 iterations averaged.
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/README.md)

> This project is in an experimental stage and is actively seeking maintainers.
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/README.md)

> channel = "1.100.1"
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/rust-toolchain.toml)

> Angular's @ngtools/webpack (bitwarden's existing webpack build)
>
> — [github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30…](https://github.com/voidzero-dev/oxc-angular-compiler/blob/0774a23ca98ebfb30513ec15a81cf8ae20d4e706/napi/angular-compiler/benchmarks/bitwarden/benchmark.ts)

> 6.4x faster than Angular CLI on Super Productivity
>
> — [voidzero.dev/posts/oxc-angular-compiler](https://voidzero.dev/posts/oxc-angular-compiler)

> 20.7x faster than Webpack + @ngtools/webpack on Bitwarden
>
> — [voidzero.dev/posts/oxc-angular-compiler](https://voidzero.dev/posts/oxc-angular-compiler)

> It does not implement Angular's cross-file optimizations or support template type-checking.
>
> — [voidzero.dev/posts/oxc-angular-compiler](https://voidzero.dev/posts/oxc-angular-compiler)

> The project will not be maintained.
>
> — [voidzero.dev/posts/oxc-angular-compiler](https://voidzero.dev/posts/oxc-angular-compiler)

> APR 10, 2026
>
> — [voidzero.dev/posts/oxc-angular-compiler](https://voidzero.dev/posts/oxc-angular-compiler)

> In v17 and higher, the new build system provides an improved way to build Angular applications.
>
> — [angular.dev/tools/cli/build-system-migration](https://angular.dev/tools/cli/build-system-migration)

> New applications will use this new build system by default via the application builder.
>
> — [angular.dev/tools/cli/build-system-migration](https://angular.dev/tools/cli/build-system-migration)

</details>
