# Facetpack (@ecrindigital/facetpack: OXC-based Metro transformer and resolver for React Native via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> An OXC transformer for Metro whose per-file transforms are roughly 20x+ faster than Babel, but whose READMEs give conflicting numbers.

| | |
|---|---|
| **Beats** | Metro's Babel transformer (benchmarked as @babel/core with preset-react and preset-typescript) and enhanced-resolve |
| **Claimed result** | README: "36x faster transforms"; Transform 2.47ms (Babel) vs 64µs, Resolve 31.6ms vs 10.8ms (Apple M3 Max). Native README: transform small 244 µs vs 7.9 µs (31x), large 38x, resolve 10.8 ms vs 4.85 ms (2.2x). Committed run: 80-line component mean 1.2391345999999976 ms vs 0.0556416900000113 ms |
| **Workload** | Transforming 25- and 80-line React Native TSX components; resolving modules |
| **Metric** | mean time per transform or resolve call |
| **Hardware** | Apple M3 Max |
| **OS** | macOS |
| **Toolchain** | Node v24.3.0 and Bun 1.3.3 (committed run); OXC via napi-rs |
| **Measured** | 2025-12-24 |
| **Last commit** | 2026-04-11 |
| **Platforms** | Prebuilt napi-rs binaries for macOS, Linux (x64 and arm64, glibc) and Windows x64 |
| **Install** | npm install @ecrindigital/facetpack |
| **Links** | [repository](https://github.com/ecrindigital/facetpack) · [documentation](https://www.npmjs.com/package/@ecrindigital/facetpack) · [benchmark](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/README.md) |

## Verdict

The project quotes three different transform figures that do not agree with each other: "36x" in the root README, 31x/38x in the native package README and "~20x faster" in the facetpack README. Its one committed benchmark run (Apple M3 Max, Node v24.3.0) shows mean 1.239 ms against 0.0556 ms for an 80-line component, about 22x (derived from page data), not the README's 2.47 ms against 64 µs. The resolve figures conflict outright: 10.8 ms is Facetpack's time in one README and enhanced-resolve's in the other. A 20x-plus per-file gain over Babel is consistent with OXC elsewhere, but these are single-component microbenchmarks, not Metro bundle or reload times.

**Why tier D:** README tables without provenance that disagree with each other and with the committed run file; the committed harness compares minimal Babel presets on 25- and 80-line snippets. First-party.

## Use it when

- Metro transform time dominates your React Native dev loop and your code needs no custom Babel plugins

## Skip it when

- You rely on Babel plugins such as Reanimated's worklets, which need Babel to stay
- You expect whole-bundle speedups of the per-file ratio

## How it is fast

OXC parses and strips TypeScript and JSX in native Rust in one pass, where Babel builds a JS AST and runs preset visitors over it. Resolution is batched in Rust.

## What it costs

- Falls back to Babel for Flow packages
- Native addon per platform

## Problems with the evidence

- Conflicting figures across READMEs
- Microbenchmarks on small snippets, not Metro builds
- The Babel baseline uses minimal presets, not babel-preset-expo

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> - **36x faster transforms** — Rust-powered OXC replaces Babel
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/README.md)

> | Transform | 2.47ms | **64µs** | | Resolve | 31.6ms | **10.8ms** |  <sub>Apple M3 Max</sub>
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/README.md)

> | Transform (small) | 244 µs | 7.9 µs | **31x** | | Transform (large) | 2.47 ms | 64 µs | **38x** | | Resolve (batch) | 10.8 ms | 4.85 ms | **2.2x** |
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/packages/facetpack-native/README.md)

> | Transform | ~20x faster |
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/packages/facetpack/README.md)

> "cpu": "Apple M3 Max"
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/examples/benchmark/data/f420d860-a506-408c-80ad-05e7af7b425b.json)

> "name": "Large Component (80 lines)",
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/examples/benchmark/data/f420d860-a506-408c-80ad-05e7af7b425b.json)

> "mean": 1.2391345999999976,
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/examples/benchmark/data/f420d860-a506-408c-80ad-05e7af7b425b.json)

> "mean": 0.0556416900000113,
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/examples/benchmark/data/f420d860-a506-408c-80ad-05e7af7b425b.json)

> "node": "v24.3.0"
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/examples/benchmark/data/f420d860-a506-408c-80ad-05e7af7b425b.json)

> "license": "MIT"
>
> — [github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abf…](https://github.com/ecrindigital/facetpack/blob/14dd668aa4a6af8e2bee613c7abff1be06a20529/packages/facetpack/package.json)

</details>
