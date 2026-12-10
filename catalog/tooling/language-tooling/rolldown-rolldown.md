# Rolldown (JavaScript bundler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust bundler with Rollup's API, built on Oxc; its homepage claims about 25x over Rollup, but its own CI no longer measures Rollup and shows it only 1.1x-1.3x faster than esbuild.

| | |
|---|---|
| **Beats** | Rollup (with esbuild for transforms and minification), the bundler Rolldown replaces in Vite; also esbuild 0.28.2 and Rspack 2.3.5 |
| **Claimed result** | rolldown.rs: Rolldown 1.61s, esbuild 1.70s, rspack 4.07s, Rollup + esbuild 40.10s bundling 19k modules. CI on apps/10000 (19014 modules, production mode with minification and sourcemaps), hyperfine mean: Ubuntu rolldown 1788.42 ms, esbuild 2308.14 ms, rspack 3531.69 ms, bun 911.80 ms, parcel 1133.66 ms; macOS rolldown 2696.61 ms, esbuild 3305.59 ms, rspack 5112.93 ms; Windows rolldown 1847.70 ms, esbuild 2079.63 ms, rspack 3347.28 ms. Rolldown is 1.13x to 1.29x faster than esbuild and 1.8x to 2.0x faster than Rspack, and bun is 2.0x faster than Rolldown on Ubuntu (derived from page data) |
| **Workload** | Bundling a synthetic React app of 10,000 JSX components plus 9,014 JavaScript modules from node_modules (19,014 modules) for production with minification and sourcemaps; each tool's build script under hyperfine with its default run count, no plugins in the Rolldown config |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | GitHub Actions ubuntu-latest, macos-latest and windows-latest runners (CPU not stated) |
| **OS** | Ubuntu, macOS and Windows (GitHub Actions latest images) |
| **Toolchain** | rolldown 1.4.0, esbuild 0.28.2, rspack 2.3.5, bun 1.4.5 and parcel 3.0.0-alpha.5 npm packages |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | npm package with prebuilt binaries for Linux, macOS and Windows; the Rust crates are published but most use goes through Node.js or Vite 8 |
| **Install** | npm install rolldown (or Vite 8+, which bundles with it); cargo add rolldown for the Rust crate |
| **Links** | [repository](https://github.com/rolldown/rolldown) · [documentation](https://rolldown.rs/) · [benchmark](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md) |

## Verdict

rolldown.rs shows Rolldown bundling 19k modules in 1.61s against 40.10s for Rollup + esbuild, about 25x (derived from page data), with no machine or date. The project's own CI no longer runs Rollup, because of its long build times. What CI does measure on the same 19,014-module app (December 2026) is Rolldown 1.4.0 at 1788.42 ms against esbuild's 2308.14 ms and Rspack's 3531.69 ms on Ubuntu, 1.3x and 2.0x faster, but bun 1.4.5 (911.80 ms) and Parcel 3.0.0-alpha.5 (1133.66 ms) were faster than Rolldown on all three operating systems.

**Why tier B:** Beyond the project's own homepage figure and CI, an independent benchmark by the Rspack team (December 2026, GitHub Actions macOS, public configs) times Rolldown against Rollup with native transforms and against esbuild and Parcel on a production build.

## Use it when

- Moving a Rollup or Vite build to a native bundler while keeping Rollup's plugin API
- Large production builds where Rollup's build time is the bottleneck

## Skip it when

- Build time is all that matters and you are not tied to Rollup's API: bun and Parcel 3 alpha were faster in the same CI run
- You already use esbuild and are happy with its output; the gap was 1.1x to 1.3x

## How it is fast

Rolldown parses, transforms and minifies with Oxc's crates in native code and processes modules in parallel across threads, while Rollup is single-threaded JavaScript that hands transforms to plugins. Against esbuild, another parallel native bundler, the margin is small.

## What it costs

- JavaScript plugin hooks run in Node.js and are called across the Rust-JavaScript boundary, so plugin-heavy builds keep part of Rollup's cost
- The Rust crates have no stable public API; the supported interface is the npm package

## Problems with the evidence

- First-party benchmark on a synthetic app; the README warns results vary heavily by OS and hardware, and the macOS runs have large deviations (±657.44 ms for Rolldown)
- The 25x over Rollup comes only from the homepage, with no machine, date or Rollup version; Rollup is skipped in CI
- The benchmark config uses no JavaScript plugins; real Rollup-style builds call plugin hooks across the Rust-JavaScript boundary, which this does not measure
- An independent run by the Rspack team (build-tools-performance, GitHub Actions macos-15, 2026-12-03) did include Rollup: on its popular-libs app (50 libraries, production build with minification) Rolldown 1.3.2 took 865 ms against 6716 ms for Rollup 4.68.3 with SWC transforms and minification, about 7.8x (derived from page data), not 25x, and esbuild 0.28.2 (765 ms) and Parcel 3.0.0-alpha.5 (608 ms) were faster than Rolldown; Rolldown's output was 1857.4 kB against Rollup's 1770.7 kB.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> Rolldown / 1.61s esbuild / 1.70s rspack / 4.07s Rollup + esbuild / 40.10s Benchmark bundling 19k modules.
>
> — [rolldown.rs/](https://rolldown.rs/)

> - `apps/10000`: 19014 modules(10000 JSX components + 9014 JS modules in node_modules)
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> - Rollup is skipped in CI runs due to long build times, but its configs and `build:rollup` scripts remain available in each app to run locally.
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> ### Ubuntu Latest (updated 2026-12-06)
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> | bun      | 1.4.5         |        911.80 ±  28.81 ms | 1.0x       | 4.95 MB | not found | 12.39 MB   | | parcel   | 3.0.0-alpha.5 |       1133.66 ±  61.81 ms | 1.2x       | 6.07 MB | 42 B      | 16.13 MB   | | rolldown | 1.4.0         |       1788.42 ±  55.34 ms | 2.0x       | 5.00 MB | not found | 13.60 MB   | | vite     | 8.4.1         |       2093.59 ±  45.49 ms | 2.3x       | 4.98 MB | not f…
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> | rolldown | 1.4.0         |       2696.61 ± 657.44 ms | 2.5x       | 5.00 MB | not found | 13.60 MB   | | esbuild  | 0.28.2        |       3305.59 ± 448.41 ms | 3.0x       | 5.68 MB | 38 B      | 14.26 MB   | | rspack   | 2.3.5         |      5112.93 ± 1137.87 ms | 4.7x       | 4.95 MB | not found | 12.24 MB   |
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> | rolldown | 1.4.0         |       1847.70 ±  51.66 ms | 1.5x       | 5.00 MB | not found | 14.02 MB   | | esbuild  | 0.28.2        |       2079.63 ±  39.05 ms | 1.7x       | 5.68 MB | 38 B      | 14.68 MB   |
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> | rspack   | 2.3.5         |       3347.28 ±  79.65 ms | 2.8x       | 4.95 MB | not found | 12.66 MB   |
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> Due to different native languages and architectural differences, the results may have heavy variance depending on what operating system and hardware you are using the run the benchmarks.
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/README.md)

> let cmd = `${hyperfineBin} --export-json ${escapeShellArg(tempJsonFile)}`;
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/bench.mjs)

> output: {     minify: true,     sourcemap: true,
>
> — [github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc8…](https://github.com/rolldown/benchmarks/blob/5cf90e175bbb47984065fafa861ebc865e5db4fa/apps/10000/rolldown.config.mjs)

> (2026-12-03 UTC+8, benchmark commit `daf190a0`)
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> A browser app that imports a small number of live exports from 50 popular, modern frontend libraries to compare tree-shaking quality across bundlers.
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rollup 4.68.3        | 6716ms           | 6995ms             | 1770.7kB🥇  | 545.4kB🥇    |
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Rolldown 1.3.2       | 865ms🥉          | 698ms              | 1857.4kB    | 561.2kB      |
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | esbuild 0.28.2       | 765ms🥈          | 730ms              | 2147.7kB    | 631.6kB      |
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> | Parcel 3.0.0-alpha.5 | 608ms🥇          | 417ms              | 2454.0kB    | 706.2kB      |
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> Minification is enabled in production for all tools.
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> Benchmarks run on GitHub Actions with variable hardware, which may cause inconsistent results.
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/README.md)

> import { minify, swc } from 'rollup-plugin-swc3';
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/shared/rollup.config.mjs)

> os: [macos-15]
>
> — [github.com/rspack-contrib/build-tools-performance/blob/950164f9274d…](https://github.com/rspack-contrib/build-tools-performance/blob/950164f9274da08ce24c86d20bf9382252f70342/.github/workflows/benchmark.yml)

</details>
