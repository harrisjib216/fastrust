# @napi-rs/escape

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> napi-rs HTML escaper; on real pages a third-party run found it 12-14% slower than plain escape-html, and its README only beats escape-goat.

| | |
|---|---|
| **Beats** | escape-html (the standard JavaScript HTML escaper used by Express); the package's own README compares against escape-goat instead |
| **Claimed result** | Apple M2 Max, node 22.15.1: skk.moe escape-html 231.02 µs vs @napi-rs/escape 262.46 µs; github.com 771.81 vs 878.95 µs. Project README (Apple M5 Max, against escape-goat): napi 2915 ops/s vs javascript 2016 ops/s on the large input |
| **Workload** | HTML-escape the full HTML of real web pages (skk.moe, github.com, stackoverflow.com and others) per call |
| **Metric** | mean µs per call (mitata); ops/s (tinybench) in the project README |
| **Hardware** | Apple M2 Max (third-party run); Apple M5 Max (project README) |
| **OS** | macOS (arm64-darwin) |
| **Toolchain** | node 22.15.1, mitata 1.x, @napi-rs/escape ^1.0.1, escape-html ^1.0.3 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Node.js native addon (napi-rs) for Windows, macOS, Linux (glibc and musl), Android and FreeBSD |
| **Install** | npm install @napi-rs/escape |
| **Links** | [repository](https://github.com/napi-rs/fast-escape) · [documentation](https://www.npmjs.com/package/@napi-rs/escape) · [benchmark](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md) |

## Verdict

An independent mitata run on real web pages (Apple M2 Max, Node 22.15.1) found the published @napi-rs/escape 1.0.1 slower than plain escape-html on every page: 262.46 vs 231.02 µs on skk.moe and 878.95 vs 771.81 µs on github.com, about 12-14% slower. The project's own table beats only escape-goat, which that run measured at roughly twice escape-html's time. The repository has since moved to html-escape-simd (1.0.3), but npm still serves 1.0.1 from 2022.

**Why tier B:** Third-party benchmark by the fast-escape-html author with CPU, Node.js version, harness (mitata) and real HTML inputs; the comparison is against the npm release, not the unpublished SIMD rewrite.

## Skip it when

- You want faster HTML escaping in Node.js: escape-html or fast-escape-html were faster in the independent run
- You want to avoid a native addon for a string operation

## How it is fast

Escaping is a single linear scan that V8 already JIT-compiles well in escape-html; the addon must copy the string into Rust and the result back, which costs about as much as the scan saves. The repository's new html-escape-simd backend may change this, but it has not been released or measured independently.

## What it costs

- A native addon per platform for a few hundred lines of JavaScript-equivalent work

## Problems with the evidence

- The independent run measured npm 1.0.1, not the repository's unreleased html-escape-simd version
- The project's own benchmark baseline is escape-goat, one of the slowest JavaScript escapers in the third-party run

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> cpu: Apple M2 Max runtime: node 22.15.1 (arm64-darwin)
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> escape-html                  231.02 µs/iter 235.46 µs
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> @napi-rs/escape              262.46 µs/iter 263.04 µs
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> escape-html                  771.81 µs/iter 777.13 µs
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> @napi-rs/escape              878.95 µs/iter 899.88 µs
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> Even faster than the Rust-based `@napi-rs/escape` with real world HTMLs (see benchmark below)!
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/README.md)

> "@napi-rs/escape": "^1.0.1",
>
> — [github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133f…](https://github.com/SukkaW/fast-escape-html/blob/bc38dc982e180da6da48816133fd39a0d11bb27d/package.json)

> │ 0       │ 'napi'           │ '351969 ± 0.90%' │ '333000 ± 6041.5' │ '2915 ± 0.40%'         │ '3003 ± 55'            │ 2844    │
>
> — [github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef4069…](https://github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef40698688c0990/README.md)

> │ 3       │ 'javascript'     │ '523565 ± 1.65%' │ '474708 ± 13209'  │ '2016 ± 0.67%'         │ '2107 ± 59'            │ 1910    │
>
> — [github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef4069…](https://github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef40698688c0990/README.md)

> import { htmlEscape } from 'escape-goat'
>
> — [github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef4069…](https://github.com/napi-rs/fast-escape/blob/d98bcf0816399122298de7e84ef40698688c0990/bench/index.ts)

</details>
