# Pledgepack (Rust + Zig JavaScript bundler and dev server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (Oxc, Lightning CSS, Axum) with Zig for file I/O and import scanning` · `MIT` · 🟢 active

> A Rust+Zig bundler described as faster than Vite, Webpack and Turbopack, whose only published comparison was withdrawn by its authors as fabricated.

| | |
|---|---|
| **Beats** | Vite, the default JavaScript dev server and bundler (also Webpack and Turbopack, named in the package description) |
| **Claimed result** | Package description: 'Like Vite, Webpack, or Turbopack — but faster'; retracted earlier numbers: 'cold start ~45ms vs Vite's ~320ms', 'HMR latency ~8ms'. |
| **Workload** | None published. The bench/ harness builds a synthetic TypeScript project of N tiny modules (300 and 2,000) with each tool and records cold/warm build time, output size and correctness. |
| **Metric** | build time |
| **Measured** | 2026-09-15 |
| **Last commit** | 2026-09-25 |
| **Platforms** | Native binary distributed through npm |
| **Install** | npm install pledgepack |
| **Links** | [repository](https://github.com/pledgeandgrow/pledgepack) · [documentation](https://www.npmjs.com/package/pledgepack) · [benchmark](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/docs/BENCHMARK.md) |

## Verdict

The npm package description still says 'Like Vite, Webpack, or Turbopack — but faster', but the project's own benchmark document retracts the only comparative numbers it ever published (such as 'cold start ~45ms vs Vite's ~320ms' and 'HMR latency ~8ms') as not produced by any benchmark tooling in the codebase. A comparative harness against esbuild, rolldown, rspack and vite now exists in bench/, but no results from it are published, so no speed claim stands.

**Why tier D:** The only numbers are ones the authors have withdrawn as fabricated; the harness exists but has no published results.

## Skip it when

- You are choosing it for speed: there are no valid published comparisons with Vite, esbuild, rolldown or rspack
- You need a mature bundler: the project's own readiness log records a CLI that segfaulted on every invocation until 2026-09-15

## How it is fast

Design only, unmeasured: a native binary with no Node.js startup, Oxc for parsing and transforms, Zig SIMD import scanning and batched file I/O, an arena-allocated module graph and content-hash (blake3) caching.

## What it costs

- Young project with Rust and Zig native components

## Problems with the evidence

- Earlier comparative numbers were removed as not produced by any benchmark in the codebase
- bench/ can compare it with esbuild, rolldown, rspack and vite, but no results are committed

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> "description": "A Rust+Zig bundler with incremental computation, JS plugins, and Rollup-quality output. Like Vite, Webpack, or Turbopack — but faster.",
>
> — [github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf1…](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/package.json)

> It presented specific, precise-looking comparative numbers > against Vite, Turbopack, esbuild, and webpack (e.g. "cold start ~45ms vs > Vite's ~320ms", "HMR latency ~8ms") formatted as measured results
>
> — [github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf1…](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/docs/BENCHMARK.md)

> **These numbers were not produced by any benchmark tooling that > exists in this codebase.**
>
> — [github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf1…](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/docs/BENCHMARK.md)

> None of these three currently compare against Vite, Turbopack, esbuild, or webpack.
>
> — [github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf1…](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/docs/BENCHMARK.md)

> Runs the same synthetic project through pledgepack, esbuild, rolldown, rspack and vite, and reports **speed**, **output size** and **output quality**.
>
> — [github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf1…](https://github.com/pledgeandgrow/pledgepack/blob/bc77f11f9b8508f53c1dfedaf10990c7bdeb21a2/bench/README.md)

</details>
