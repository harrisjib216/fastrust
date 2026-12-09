# Parcel v3 (bundler with a Rust core, alpha)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Zero-config bundler whose v3 alpha moves the core to Rust; 9x-20x faster cold builds than webpack with SWC in an independent December 2026 run, with larger output.

| | |
|---|---|
| **Beats** | webpack 5.112.2 with swc-loader and the SWC minifier; Rspack 2.3.5 and Vite 8.3.8 in the same run |
| **Claimed result** | Cold production build, Parcel 3.0.0-alpha.5 vs webpack 5.112.2 (GitHub Actions macos-15, 2026-12-03): react-dashboard 3920ms vs 70185ms, react-1k 289ms vs 5688ms, react-5k 657ms vs 12252ms, popular-libs 608ms vs 5654ms; cached 3782ms vs 23549ms, 291ms vs 1605ms, 615ms vs 3809ms, 417ms vs 1089ms. Dev startup 4377ms vs 11257ms, 1013ms vs 5166ms, 1033ms vs 11174ms; HMR 283ms vs 573ms, 152ms vs 393ms, 197ms vs 1164ms. Output 12390.4kB vs 8662.4kB, 1068.7kB vs 847.3kB, 3559.5kB vs 2710.7kB, 2454.0kB vs 1850.1kB. That is 9.3x to 19.7x on cold builds, 2.6x to 6.2x cached, 2.6x to 10.8x on dev startup and 2.0x to 5.9x on HMR, with 26% to 43% larger output (derived from page data). Rspack 2.3.5 cold builds: 7921ms, 685ms, 1809ms, 1467ms. Parcel's site: 10-100x faster than other JavaScript-based tools |
| **Workload** | Four of the harness's six apps include Parcel: a synthetic React dashboard (60 lazy routes, 37 libraries), React apps with 1,000 and 5,000 components, and a page importing 50 popular libraries; production builds with minification, dev-server startup to page load, and HMR |
| **Metric** | wall time (median of 3 runs after 2 warm-ups by default); output size; memory |
| **Hardware** | GitHub Actions macos-15 runner (variable hardware) |
| **OS** | macOS 15 |
| **Toolchain** | Node.js 24.22.2; Parcel 3.0.0-alpha.5; webpack 5.112.2 with swc-loader and the SWC minifier |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Node.js package with prebuilt native binaries (v3 alpha); v2 is JavaScript with Rust compilers |
| **Install** | npm install -D parcel@next (v3 alpha); npm install -D parcel for v2 |
| **Links** | [repository](https://github.com/parcel-bundler/parcel) · [documentation](https://v3.parceljs.org/) · [benchmark](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md) |

## Verdict

Parcel's site says its Rust compilers are 10-100x faster than JavaScript-based tools. In the Rspack team's December 2026 run, the Parcel v3 alpha (now written in Rust) built four apps 9.3x to 19.7x faster than webpack with SWC on a cold cache and was the fastest bundler measured in three of them, but only 2.6x to 6.2x faster with webpack's cache warm, its HMR was 2.0x to 5.9x faster, and its output was 26% to 43% larger than webpack's.

**Why tier A:** Independent of Parcel: a public harness run by the Rspack team, with configs, a lockfile, tool versions, Node.js 24.22.2 and a macos-15 GitHub Actions runner stated and results tied to a CI run. Parcel's own '10-100x' has no linked benchmark.

## Use it when

- Cold CI builds dominate and you want little configuration
- Apps like those where Parcel had the fastest cold build in this run: the React dashboard, the 5,000-component app and the 50-library page

## Skip it when

- Bundle size matters: output was 26% to 43% larger than webpack's in every case measured
- You need a stable release: v3 is an alpha, and v2 (a JavaScript core) was not measured

## How it is fast

Parcel v3 runs graph building, resolution, transformation (SWC for JavaScript, Lightning CSS for CSS), packaging and optimisation in Rust across all cores, where v2 coordinated Rust compilers from a JavaScript core. Its cache is always on, so cold and cached builds are close (289 ms vs 291 ms on react-1k); webpack gains most from its persistent cache, which is why the gap drops from 9x-20x cold to 2.6x-6.2x warm.

## What it costs

- Larger bundles than webpack, Rspack or Vite in this run
- Less configurable than webpack; plugin APIs differ between v2 and v3

## Problems with the evidence

- Measured by the Rspack team, a competitor; Parcel appears in four of the six apps only
- Parcel 3.0.0-alpha.5 is pre-release software; results for Parcel v2 are not in this run
- Shared GitHub Actions macOS runners, which the README says vary
- Parcel's '10-100x faster' on its homepage is about its compilers against JavaScript-based compilers, with no linked benchmark

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-08</summary>

> These are 10-100x faster than other JavaScript-based tools!
>
> — [parceljs.org/](https://parceljs.org/)

> Parcel is written in Rust for native performance, taking advantage of all of your CPU cores.
>
> — [v3.parceljs.org/](https://v3.parceljs.org/)

> | Rspack CLI 2.3.5     | 2748ms🥇           | 2028ms🥇             | 115ms🥈 |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 11257ms            | 7388ms               | 573ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 4377ms🥉           | 4436ms               | 283ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 7921ms🥉         | 3479ms🥈           | 8695.5kB🥈  | 1123.7kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 70185ms          | 23549ms            | 8662.4kB🥇  | 1120.5kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 3920ms🥇         | 3782ms             | 12390.4kB   | 1127.1kB     |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5166ms             | 4295ms               | 393ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 1013ms🥇           | 695ms🥇              | 152ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 685ms🥉          | 229ms🥇            | 847.1kB     | 229.2kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5688ms           | 1605ms             | 847.3kB     | 230.3kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 289ms🥈          | 291ms🥉            | 1068.7kB    | 249.2kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 11174ms            | 9667ms               | 1164ms  |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 1033ms🥇           | 1295ms               | 197ms   |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 1809ms🥉         | 699ms🥈            | 2707.4kB🥉  | 682.3kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 12252ms          | 3809ms             | 2710.7kB    | 682.2kB🥈    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 657ms🥇          | 615ms🥇            | 3559.5kB    | 789.9kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rspack CLI 2.3.5     | 1467ms           | 293ms🥈            | 1830.2kB    | 557.2kB🥉    |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | webpack 5.112.2      | 5654ms           | 1089ms             | 1850.1kB    | 565.6kB      |
>
> — [github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce2…](https://github.com/rstackjs/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 608ms🥇          | 417ms              | 2454.0kB    | 706.2kB      |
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
