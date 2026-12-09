# oxc-coverage-instrument (Rust Istanbul coverage instrumenter on the Oxc parser, against istanbul-lib-instrument and Vitest's instrumenter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust Istanbul instrumenter on Oxc: about 30x faster than istanbul-lib-instrument and 5x faster than Vitest's fork at inserting counters, though whole test runs barely change.

| | |
|---|---|
| **Beats** | istanbul-lib-instrument 6.0.3 (used by babel-plugin-istanbul, Karma and vite-plugin-istanbul) and Vitest 5.1's own Istanbul instrumenter, plus the other Istanbul packages each component replaces |
| **Claimed result** | GitHub Actions ubuntu-24.04 (AMD EPYC 9V74), Node.js 26.13.1, five pinned library builds, median of 15: instrument 156 ms against istanbul-lib-instrument 6.0.3's 4798 ms (30.8x) and @vitest/istanbul-lib-instrument 2.1.0's 799 ms (5.1x); lcov report 2.6x; but v8-to-istanbul 9.3.0 0.4x and the html report 0.03x. Whole Vitest 5.1.1 runs: hono 23.7 s to 23.4 s, date-fns (browser mode) 33.4 s to 31.1 s |
| **Workload** | Instrumenting, converting, remapping and reporting coverage for the five library builds in scripts/real-world-corpus.json; separately, full Vitest 5.1.1 test runs of h3, hono, date-fns and es-toolkit with Istanbul coverage |
| **Metric** | wall time summed over five files (median of 15 after 2 warm-ups); whole-run wall time (median of 3) |
| **Hardware** | GitHub Actions ubuntu-24.04 runner, AMD EPYC 9V74 (4 cores for the Vitest runs) |
| **OS** | Linux (Ubuntu 24.04) |
| **Toolchain** | Node.js 26.13.1, release build of the native binding; Vitest 5.1.1 with oxc-coverage-instrument 0.21.2 for the end-to-end table |
| **Measured** | 2026-11-19 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js addon with prebuilt binaries for macOS (x64, arm64), Linux (x64, arm64), Windows (x64, arm64) and a WASI fallback; also a Rust crate and CLI |
| **Install** | npm install -D oxc-coverage-instrument |
| **Links** | [repository](https://github.com/fallow-rs/oxc-coverage) · [documentation](https://www.npmjs.com/package/oxc-coverage-instrument) · [benchmark](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md) |

## Verdict

The README's per-component table backs the headline: instrumenting five pinned library builds takes 156 ms against 4798 ms for istanbul-lib-instrument (30.8x) and 799 ms for Vitest's fork (5.1x). It is also unusually frank that the gain mostly disappears end to end: whole Vitest 5.1 runs in Node.js are 0.1-0.3 s shorter, several replacement components are slower (v8-to-istanbul 0.4x, the html report 0.03x), and in a Babel run the plugin 'is not much faster' than babel-plugin-istanbul.

**Why tier A:** Benchmark script (scripts/replacement-benchmarks.mjs) and pinned corpus in the repository, run on a stated GitHub Actions runner (AMD EPYC 9V74, ubuntu-24.04) with Node.js 26.13.1 and package versions named; the end-to-end Vitest numbers link the CI run. First-party.

## Use it when

- You use Istanbul coverage in browser mode, Karma, vite-plugin-istanbul or older Vitest (5.0, 4.1), where the README measured 5.7x to 13.4x on the instrumenter step
- You want Istanbul-identical coverage data from a faster instrumenter (compat: 'istanbul')

## Skip it when

- You run Vitest 5.1 in Node.js: whole runs were 0.1 to 0.3 s shorter, within noise for some projects
- You mostly run through Babel: Babel's own parse and print dominate
- Your code uses Flow or Babel-only syntax proposals, which the native parser does not parse

## How it is fast

Counter insertion happens in Rust on Oxc's AST through a Node-API addon, instead of Babel's JavaScript parser, traversal and generator inside istanbul-lib-instrument. The README notes that this step is a small share of a test run (about 1 s or less with Vitest 5.1), and that as a Babel plugin Babel still parses and prints the code, which dominates.

## What it costs

- A native addon per platform
- Babel plugin mode cannot be combined with another parserOverride plugin

## Problems with the evidence

- First-party benchmarks, though on CI with scripts in the repository
- Several replaced components are slower: v8-to-istanbul (0.4x, but it does less work), the summary and some reports (0.9x) and the html report (0.03x, because it highlights source in Rust)
- End-to-end ranges overlapped with the baseline in some runs; local reruns gain less because Vitest caches instrumented files
- Unofficial community project, not part of the Oxc project

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Faster Istanbul coverage for JavaScript and TypeScript. It replaces the step of Istanbul coverage that inserts the coverage counters into your code, with Rust code built on the [Oxc](https://oxc.rs) parser. The coverage numbers stay the same.
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> Measured on 2026-11-19 on a GitHub Actions `ubuntu-24.04` runner (AMD EPYC 9V74, Linux), Node.js 26.13.1, with the release build of the native binding.
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> five pinned library builds of `scripts/real-world-corpus.json`, in one Node.js process, as the median of 15 runs after 2 warm-up runs, from `scripts/replacement-benchmarks.mjs`.
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | Instrument | `istanbul-lib-instrument` 6.0.3 | 4798 | 156 | 30.8x | | Instrument | `@vitest/istanbul-lib-instrument` 2.1.0 | 799 | 156 | 5.1x |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | V8 to Istanbul | `v8-to-istanbul` 9.3.0 | 64 | 162 | 0.4x |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | `lcov` report | same, as `lcovonly` | 200 | 76 | 2.6x |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | `html` report | same | 249 | 7939 | 0.03x |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | [hono](https://github.com/honojs/hono) (web framework) | 1.1 s | 0.4 s | 20.5 s | 23.7 s | 23.4 s | 23.7 s |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> | [date-fns](https://github.com/date-fns/date-fns) (date library, browser mode) | 0.6 s | 0.3 s | 21.5 s | 33.4 s | 31.1 s | 24.7 s |
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> Vitest 5.1.1, `oxc-coverage-instrument` 0.21.2 from npm
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> - **In Node.js tests, a Vitest 5.1 run gains little or nothing.**
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> 5.7x to 13.4x faster
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> In a Babel run the gain is small, because Babel still parses and prints the code.
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/README.md)

> "license": "MIT"
>
> — [github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b…](https://github.com/fallow-rs/oxc-coverage/blob/90135a89c0f5c3a97562e5511a3b775bfa70aa1d/crates/oxc_coverage_instrument_napi/package.json)

</details>
