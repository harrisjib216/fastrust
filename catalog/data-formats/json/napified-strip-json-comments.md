# @napified/strip-json-comments (napi-rs drop-in for the strip-json-comments npm package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · ⚪ unknown

> A napi-rs port of strip-json-comments whose README claims 2.7x-5.6x, contradicted by an implausible results file in the same repo; beta.

| | |
|---|---|
| **Beats** | strip-json-comments (Sindre Sorhus's pure-JS package, the usual way to read JSONC config files in Node.js) |
| **Claimed result** | README: 3.71x (0.28 KB config), 4.38x (1.45 KB tsconfig.json), 3.96x (93.79 KB), 2.67x (111.83 KB), 5.64x (3.31 MB); 'Average speedup: 3.80x' |
| **Workload** | Stripping comments from five JSON fixtures from 0.28 KB to 3.31 MB |
| **Metric** | operations per second (tinybench) |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | Node.js v22, tinybench; strip-json-comments ^5.0.3; napi-rs 3 |
| **Measured** | 2026-01-27 |
| **Last commit** | 2026-02-01 |
| **Platforms** | Prebuilt binaries for macOS (x64, arm64), Linux x64 and Windows x64 |
| **Install** | npm i @napified/strip-json-comments |
| **Links** | [repository](https://github.com/napified/strip-json-comments) · [documentation](https://www.npmjs.com/package/@napified/strip-json-comments) · [benchmark](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md) |

## Verdict

The README table (Apple M1 Pro, Node.js v22) shows 2.67x-5.64x over strip-json-comments, averaging 3.80x, but the repo's own BENCHMARK_RESULTS.md at the same commit gives quite different and implausible figures (95,234,567 vs 25,123,456 ops/sec even for the 3.31 MB stress fixture, which the README measures at 71 vs 13 ops/sec), so the published results are internally inconsistent; the package is also a 0.1.0 beta.

**Why tier D:** First-party README table with the chip and Node major version and a committed tinybench script, but a second results file in the same repo contradicts it by several orders of magnitude, so neither table can be relied on as a measured run.

## Use it when

- You strip comments from large JSONC files in a hot path and can verify the speedup on your own data

## Skip it when

- You read a handful of config files at startup, where the JS package takes microseconds
- You need platforms beyond macOS, Linux x64 and Windows x64

## How it is fast

A byte-level state machine in Rust with an ASCII fast path replaces the JS character loop, and the result is built by slicing the input instead of concatenating strings.

## What it costs

- A native addon per platform for a tiny dependency-free JS package

## Problems with the evidence

- BENCHMARK_RESULTS.md disagrees with the README by orders of magnitude
- Only Node.js major version given
- Beta release

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked on Apple M1 Pro, Node.js v22:
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | 0.28 KB    | Config file | 164,011    | 608,696        | **3.71x** |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | 1.45 KB    | tsconfig.json | 38,824   | 169,948        | **4.38x** |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | 93.79 KB   | package-lock | 773        | 3,060          | **3.96x** |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | 111.83 KB  | Complex nested | 541      | 1,446          | **2.67x** |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | 3.31 MB    | Stress test | 13         | 71             | **5.64x** |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> **Average speedup: 3.80x** (min: 2.67x, max: 5.64x)
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/README.md)

> | small        | 95,234,567       | 25,123,456         | 3.79x   |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/BENCHMARK_RESULTS.md)

> | stress       | 75,890,234       | 19,876,543         | 3.82x   |
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/BENCHMARK_RESULTS.md)

> import jsStripJsonComments from 'strip-json-comments'
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/benchmark/bench.ts)

> import { Bench } from 'tinybench'
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/benchmark/bench.ts)

> "strip-json-comments": "^5.0.3",
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/package.json)

> "version": "0.1.0-beta.1",
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/package.json)

> "license": "MIT",
>
> — [github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f…](https://github.com/napified/strip-json-comments/blob/87b70f16f36fc48ff4f73f5a5075c4830dcffa3f/package.json)

</details>
