# Rspack (webpack-compatible bundler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust bundler with webpack's configuration and plugin API; 3.9x-8.9x faster cold builds than webpack 5 (with SWC) and up to 29x faster HMR in its team's December 2026 run.

| | |
|---|---|
| **Beats** | webpack 5.112.2, already configured with swc-loader for transpiling and the SWC minifier instead of Babel and Terser |
| **Claimed result** | Cold production build, Rspack CLI 2.3.5 vs webpack 5.112.2 (GitHub Actions macos-15, 2026-12-03): react-dashboard 7921ms vs 70185ms, react-1k 685ms vs 5688ms, react-5k 1809ms vs 12252ms, react-10k 3525ms vs 23894ms, ui-components 6365ms vs 25382ms, popular-libs 1467ms vs 5654ms. Cached build: 3479ms vs 23549ms, 229ms vs 1605ms, 699ms vs 3809ms, 1887ms vs 6215ms, 1472ms vs 9376ms, 293ms vs 1089ms. Dev startup without cache: 2748ms vs 11257ms, 2244ms vs 5166ms, 1153ms vs 11174ms, 1554ms vs 21589ms; HMR 115ms vs 573ms, 113ms vs 393ms, 86ms vs 1164ms, 103ms vs 3003ms. That is 3.9x to 8.9x on cold builds, 3.3x to 7.0x cached, 2.3x to 13.9x on dev startup and 3.5x to 29x on HMR (derived from page data). Vite 8.3.8 cold builds: 5635ms, 747ms, 1246ms, 2215ms, 6058ms, 890ms. rspack.rs homepage: Rspack 1.36s dev 3.35s build 160ms hmr vs webpack 21.40s dev 28.10s build 2.78s hmr; guide: more than 10 times faster than webpack |
| **Workload** | Six apps: a synthetic React dashboard (60 lazy routes, 37 libraries), React apps with 1,000, 5,000 and 10,000 components, a page importing 19 UI libraries, and one importing 50 popular libraries; production builds with minification and target Chrome >= 93 / es2022, dev server startup to page load, and HMR after a module change |
| **Metric** | wall time (median of 3 runs after 2 warm-ups by default); output size; peak and steady memory |
| **Hardware** | GitHub Actions macos-15 runner (variable hardware) |
| **OS** | macOS 15 |
| **Toolchain** | Node.js 24.22.2; Rspack CLI 2.3.5 with builtin:swc-loader; webpack 5.112.2 with swc-loader and the SWC minifier; Vite 8.3.8 |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js package with prebuilt native bindings for Linux, macOS and Windows (x64 and arm64), plus a WebAssembly build |
| **Install** | npm install -D @rspack/core @rspack/cli |
| **Links** | [repository](https://github.com/web-infra-dev/rspack) · [documentation](https://rspack.rs/guide/start/introduction) · [benchmark](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md) |

## Verdict

Rspack's guide says it is more than 10 times faster than webpack. In the Rspack team's December 2026 run on six apps, Rspack 2.3.5 cut cold production builds 3.9x to 8.9x against webpack 5.112.2 with SWC, cached builds 3.3x to 7.0x, and dev-server startup 2.3x to 13.9x; only HMR on the 5,000- and 10,000-component apps (13.5x and 29x) and dev startup on the 10,000-component app (13.9x) passed 10x. Vite 8 on Rolldown built faster than Rspack in five of the six apps.

**Why tier A:** Public harness with every tool's config, a lockfile, tool versions in the tables, Node.js 24.22.2 and a macos-15 GitHub Actions runner named in the workflow, and results tied to a CI run and benchmark commit. First-party: the repository belongs to the Rspack team (rstackjs, formerly rspack-contrib), and the README warns that runner hardware varies.

## Use it when

- Migrating an existing webpack config and plugin set where moving to Vite would mean rewriting the build
- Large apps where webpack's dev startup and HMR take seconds: the gap grows with module count

## Skip it when

- You are choosing a new build tool and cold production builds matter most: Vite 8 on Rolldown was faster in five of six apps in the same run
- You depend on webpack plugins that reach into internals Rspack does not implement

## How it is fast

Rspack reimplements webpack's module graph, resolver, chunking and code generation in Rust and runs them across threads, with SWC built in for transpiling and minifying and Lightning CSS for CSS. webpack's core is single-threaded JavaScript even when its loaders and minifier call SWC, which is why the benchmark's webpack (already on SWC) still takes 4x to 9x longer. Incremental rebuilds track changed modules in Rust, so HMR stays near 100 ms as the app grows while webpack's rises to 3 s.

## What it costs

- Not every webpack plugin or loader works; those that touch webpack internals need Rspack-specific replacements
- Native binaries per platform instead of pure JavaScript

## Problems with the evidence

- First-party benchmark from the Rspack team; webpack, Vite and the others are configured by Rspack's maintainers
- Runs on shared GitHub Actions macOS runners, which the README says vary; three runs per tool by default
- The baseline is already fast for webpack: SWC replaces Babel and Terser, so the gap measures bundler core, not transpilers
- The homepage figures (1.36s vs 21.40s dev, 3.35s vs 28.10s build) are not tied to a dated run on the page
- Independent migrations report far smaller gains than the 10x guide claim: Yelp (May 2026, Babel kept) saw about 25% faster server-side rendering builds from the migration alone, and a 2024 personal project measured 19.1 s to 8.1 s (57.7% less) with type checking left on

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-09</summary>

> making Rspack more than 10 times faster than webpack.
>
> — [rspack.rs/guide/start/introduction](https://rspack.rs/guide/start/introduction)

> Rspack 1.36s dev 3.35s build 160ms hmr Vite 6.50s dev 1.98s build 130ms hmr webpack 21.40s dev 28.10s build 2.78s hmr
>
> — [rspack.rs/](https://rspack.rs/)

> | Rspack CLI 2.3.5     | 2748ms🥇           | 2028ms🥇             | 115ms🥈 |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 11257ms            | 7388ms               | 573ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 7921ms🥉         | 3479ms🥈           | 8695.5kB🥈  | 1123.7kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 5635ms🥈         | 4799ms             | 8699.9kB    | 1064.7kB🥈   | | webpack 5.112.2      | 70185ms          | 23549ms            | 8662.4kB🥇  | 1120.5kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 2244ms             | 1561ms               | 113ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5166ms             | 4295ms               | 393ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 685ms🥉          | 229ms🥇            | 847.1kB     | 229.2kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 747ms            | 600ms              | 825.8kB🥈   | 226.2kB🥈    | | webpack 5.112.2      | 5688ms           | 1605ms             | 847.3kB     | 230.3kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 1153ms🥉           | 913ms🥇              | 86ms🥇  |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 11174ms            | 9667ms               | 1164ms  |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 1809ms🥉         | 699ms🥈            | 2707.4kB🥉  | 682.3kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 1246ms🥈         | 1098ms             | 2541.9kB🥇  | 693.8kB      | | webpack 5.112.2      | 12252ms          | 3809ms             | 2710.7kB    | 682.2kB🥈    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5 | 1554ms🥈           | 1258ms🥇             | 103ms🥇 |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2  | 21589ms            | 17221ms              | 3003ms  |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5 | 3525ms🥉         | 1887ms🥈           | 5630.3kB🥉  | 1361.0kB🥈   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8       | 2215ms🥇         | 1896ms🥉           | 5232.5kB🥇  | 1407.5kB     | | webpack 5.112.2  | 23894ms          | 6215ms             | 5638.2kB    | 1361.1kB🥉   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5 | 6365ms🥉         | 1472ms🥈           | 4961.3kB🥈  | 1442.6kB🥈   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8       | 6058ms🥇         | 5787ms             | 4963.0kB🥉  | 1448.9kB     | | webpack 5.112.2  | 25382ms          | 9376ms             | 4974.9kB    | 1443.9kB🥉   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 1467ms           | 293ms🥈            | 1830.2kB    | 557.2kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Vite 8.3.8           | 890ms            | 1000ms             | 1826.0kB🥈  | 558.2kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5654ms           | 1089ms             | 1850.1kB    | 565.6kB      |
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

> This migration alone sped up our full server-side rendering builds by approximately 25%!
>
> — [engineeringblog.yelp.com/2026/05/optimizing-our-build-times-by-migr…](https://engineeringblog.yelp.com/2026/05/optimizing-our-build-times-by-migrating-from-webpack-to-rspack.html)

> For example, our transpilation setup still uses Babel.
>
> — [engineeringblog.yelp.com/2026/05/optimizing-our-build-times-by-migr…](https://engineeringblog.yelp.com/2026/05/optimizing-our-build-times-by-migrating-from-webpack-to-rspack.html)

> Home laptop 19.1s 8.1s (-57.7%) 3.04s (-84.16%) Work desktop 13.24s 5.57s (-57.94%) 2.44s (-81.61%)
>
> — [birtles.blog/2024/08/14/lessons-learned-switching-to-rspack/](https://birtles.blog/2024/08/14/lessons-learned-switching-to-rspack/)

</details>
