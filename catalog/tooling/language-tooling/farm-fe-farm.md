# Farm (Rust web build tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust web build tool with Vite-compatible plugins; its '20x faster than webpack, 10x faster than Vite' failed an independent 2026 run: builds 1x-2.9x faster than webpack, slower than Vite 8.

| | |
|---|---|
| **Beats** | webpack (5.91.0 with SWC in Farm's own benchmark; 5.112.2 with SWC in the independent run) and Vite (6.0 alpha in Farm's benchmark; 8.3.8, on Rolldown, in the independent run) |
| **Claimed result** | Farm's README before its v2 rewrite: 20x faster than webpack and 10x faster than Vite. Farm's own table (Macos M1 Pro): Farm 1.3.22 startup 481ms, build 651ms, root HMR 32ms; Webpack 5.91.0 (swc) 1926ms, 4144ms, 588ms; Vite 6.0.0-alpha (swc) 1716ms, 1260ms, 114ms. Independent run, Farm 1.7.11 vs webpack 5.112.2 vs Vite 8.3.8 (GitHub Actions macos-15, 2026-12-03), cold build: react-1k 1992ms vs 5688ms vs 747ms, react-5k 7136ms vs 12252ms vs 1246ms, ui-components 26512ms vs 25382ms vs 6058ms, popular-libs 3735ms vs 5654ms vs 890ms; dev startup 2112ms vs 5166ms vs 7458ms and 2194ms vs 11174ms vs 3021ms; HMR 109ms vs 393ms vs 142ms and 98ms vs 1164ms vs 130ms. That is 0.96x to 2.9x webpack's build speed, 2.7x to 5.7x slower than Vite on builds, 2.4x to 5.1x faster dev startup than webpack and 3.6x to 11.9x faster HMR (derived from page data) |
| **Workload** | Farm's benchmark: Turbopack's 1,000-component React case, dev startup to page render, HMR on root and leaf modules, and a production build. Independent run: React apps with 1,000 and 5,000 components, a page importing 19 UI libraries and one importing 50 libraries, production builds with minification, dev startup and HMR |
| **Metric** | wall time; output size |
| **Hardware** | GitHub Actions macos-15 runner (independent run); MacBook M1 Pro (Farm's run) |
| **OS** | macOS 15 (independent run); macOS (Farm's run) |
| **Toolchain** | Node.js 24.22.2; Farm 1.7.11, webpack 5.112.2 with swc-loader and the SWC minifier, Vite 8.3.8 (independent run); Farm 1.3.22, Webpack 5.91.0, Vite 6.0.0-alpha (Farm's run) |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js package with prebuilt native binaries for Linux, macOS and Windows |
| **Install** | npm install -D @farmfe/core @farmfe/cli |
| **Links** | [repository](https://github.com/farm-fe/farm) · [documentation](https://www.farmfe.org/) · [benchmark](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md) |

## Verdict

Farm's README claimed 20x faster than webpack and 10x faster than Vite until October 2026; its own September 2024 table showed 4x faster startup and 6.4x faster builds than webpack with SWC, 3.6x and 1.9x against Vite. In the Rspack team's December 2026 run, Farm 1.7.11 built 1.0x to 2.9x faster than webpack (slower on one app) and 2.7x to 5.7x slower than Vite 8; only dev startup (2.4x to 5.1x) and HMR (3.6x to 11.9x) kept a clear lead over webpack. Farm's v2 README now calls the old numbers historical.

**Why tier A:** The rejecting run is independent of Farm, with public configs, lockfile, tool versions, Node.js 24.22.2 and a macos-15 GitHub Actions runner stated. Farm's own benchmark is public code on an M1 Pro, with versions in the table but its headline multipliers not traceable to any row.

## Use it when

- Dev-server startup and HMR on a large app matter more than production build time, and you are coming from webpack

## Skip it when

- Production build time or bundle size matters: Vite 8 built 2.7x to 5.7x faster and Farm's output was the largest or second largest in every app
- You need a stable major version: Farm v2 is a release candidate and the measured 1.x line is being replaced

## How it is fast

Farm compiles modules in Rust with SWC, in parallel, and bundles partially (grouping modules into a moderate number of resource pots) in development instead of serving each module separately as Vite 5/6 did, which is where its dev-startup lead came from. Its persistent cache speeds second runs. Vite 8 moved to Rolldown and Oxc, which removed most of the build-time gap Farm's claim measured.

## What it costs

- Larger bundles: 1094.9kB vs webpack's 847.3kB on react-1k and 8510.5kB vs 4974.9kB on ui-components
- Smaller ecosystem than webpack or Vite; Vite plugins run through an adapter

## Problems with the evidence

- The independent run is by the Rspack team, a competitor; its harness is a fork of Farm's own performance-compare
- Farm's '20x' and '10x' were against webpack and Vite of 2023-2024; Vite 8 now uses Rolldown
- Farm's own benchmark lists the Rsbuild row as a second pass because Rsbuild had no cache, and mixes cold and hot runs in one table
- Shared GitHub Actions macOS runners, which the README says vary

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Farm is much faster than similar tool， **20x** faster than webpack and **10x** faster than Vite in the benchmark:
>
> — [github.com/farm-fe/farm/blob/2000ef8a790a1b565d1687cfe70564270a826e…](https://github.com/farm-fe/farm/blob/2000ef8a790a1b565d1687cfe70564270a826e15/README.md)

> Historical benchmark data and its workload are available in [performance-compare](https://github.com/farm-fe/performance-compare). These results are not measurements of this v2 candidate or guarantees for your project.
>
> — [github.com/farm-fe/farm/blob/6837ab56c6445268afc2c92fb21fe9a0e1bdf7…](https://github.com/farm-fe/farm/blob/6837ab56c6445268afc2c92fb21fe9a0e1bdf7b5/README.md)

> > Tested on Macos M1 Pro
>
> — [github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91…](https://github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91a306fc6a6d1db41b1/README.md)

> |          Farm 1.3.22           |                481ms               |     322ms     |  159ms   | 32ms  | 44ms  |  651ms  |
>
> — [github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91…](https://github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91a306fc6a6d1db41b1/README.md)

> |     Webpack 5.91.0 (swc)      |               1926ms                |    1591ms     |  335ms   | 588ms | 158ms | 4144ms  |
>
> — [github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91…](https://github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91a306fc6a6d1db41b1/README.md)

> |    Vite 6.0.0-alpha (swc)     |               1716ms                |     142ms     |  1574ms  | 114ms  | 123ms  | 1260ms  |
>
> — [github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91…](https://github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91a306fc6a6d1db41b1/README.md)

> Rsbuild currently has no caching mechanism, so we provide second pass compilation data by default
>
> — [github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91…](https://github.com/farm-fe/performance-compare/blob/9e0f10dbb66b66f213a8d91a306fc6a6d1db41b1/README.md)

> | Vite 8.3.8           | 7458ms             | 6288ms               | 142ms   | | webpack 5.112.2      | 5166ms             | 4295ms               | 393ms   | | Farm 1.7.11          | 2112ms             | 1173ms🥉             | 109ms🥉 |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 747ms            | 600ms              | 825.8kB🥈   | 226.2kB🥈    | | webpack 5.112.2      | 5688ms           | 1605ms             | 847.3kB     | 230.3kB      | | Farm 1.7.11          | 1992ms           | 1055ms             | 1094.9kB    | 266.6kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 3021ms             | 2479ms               | 130ms   | | webpack 5.112.2      | 11174ms            | 9667ms               | 1164ms  | | Farm 1.7.11          | 2194ms             | 1054ms🥉             | 98ms🥈  |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 1246ms🥈         | 1098ms             | 2541.9kB🥇  | 693.8kB      | | webpack 5.112.2      | 12252ms          | 3809ms             | 2710.7kB    | 682.2kB🥈    | | Farm 1.7.11          | 7136ms           | 2264ms             | 3459.4kB    | 803.2kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8       | 6058ms🥇         | 5787ms             | 4963.0kB🥉  | 1448.9kB     | | webpack 5.112.2  | 25382ms          | 9376ms             | 4974.9kB    | 1443.9kB🥉   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Farm 1.7.11      | 26512ms          | 7755ms             | 8510.5kB    | 2907.9kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 890ms            | 1000ms             | 1826.0kB🥈  | 558.2kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5654ms           | 1089ms             | 1850.1kB    | 565.6kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Farm 1.7.11          | 3735ms           | 1244ms             | 2326.6kB    | 778.8kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> (2026-12-03 UTC+8, benchmark commit `daf190a0`). Memory uses macOS process-tree physical footprint.
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> - webpack is configured to use SWC instead of Babel / Terser. - Vite uses Rolldown and Oxc.
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> - Benchmarks run on GitHub Actions with variable hardware, which may cause inconsistent results.
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

>         os: [macos-15]
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/.github/workflows/benchmark.yml)

>           node-version: 24.22.2
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/.github/workflows/benchmark.yml)

>     minimizer: [       new MinimizerPlugin({ minify: MinimizerPlugin.swcMinify }),
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/shared/webpack.config.mjs)

</details>
