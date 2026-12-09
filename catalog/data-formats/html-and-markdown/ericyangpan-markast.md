# markast (Rust port of marked's Markdown renderer, shipped as an npm CLI, against marked and markdown-it)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust port of marked distributed as an npm CLI: 1.4x to 1.9x marked's render speed with 99.6% output compatibility, while pulldown-cmark is several times faster.

| | |
|---|---|
| **Beats** | marked 17 (the JavaScript Markdown renderer whose output it reproduces), with markdown-it, remark and pulldown-cmark also measured |
| **Claimed result** | Apple M4, Node 22.22.1, rustc 1.93.0: comparable corpus (1485 cases) markast 4.41 ms trimmed mean against marked's 8.37 ms (1.90x) and markdown-it's 6.94 ms; marked fixtures 1.41x; CommonMark Core 1.62x; pulldown-cmark 6.80x on the same corpus |
| **Workload** | Rendering four Markdown corpora (the project README, 652 CommonMark examples, 153 marked fixtures, 1485 comparable cases) to HTML in-process |
| **Metric** | trimmed mean render time; documents and MiB per second |
| **Hardware** | Apple M4 |
| **OS** | macOS (darwin 24.6.0, arm64) |
| **Toolchain** | Node 22.22.1; rustc 1.93.0; markast measured through an in-process Rust benchmark binary, marked via marked.parse |
| **Measured** | 2026-03-13 |
| **Last commit** | 2026-03-18 |
| **Platforms** | Prebuilt CLI binaries published as platform npm packages |
| **Install** | npm i -g markast |
| **Links** | [repository](https://github.com/ericyangpan/markast) · [documentation](https://www.npmjs.com/package/markast) · [benchmark](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md) |

## Verdict

The README claims no particular speedup and its table is candid: the Rust port renders 1.41x to 1.90x as fast as marked across four suites, while pulldown-cmark, included as a 'throughput ceiling reference', is 3.85x to 8.71x. The modest gain is the price of reproducing marked's output (99.6% of 1485 cases against the marked runtime).

**Why tier A:** Harness and raw results committed (npm run bench, bench/results/latest.json), with the machine, OS, Node.js and rustc versions and warm-up/measured counts stated. First-party.

## Use it when

- You render Markdown from the command line or scripts and want marked-identical HTML faster

## Skip it when

- You render inside a Node.js process: it ships as a CLI, and spawning a process per document costs more than the gain
- You want maximum Markdown throughput and can accept CommonMark output: pulldown-cmark-based tools are several times faster

## How it is fast

It reimplements marked's lexer and renderer in Rust and runs natively, which removes JavaScript overhead but keeps marked's regex-driven, compatibility-first design; that is why it lands well short of pulldown-cmark's pull-parser architecture.

## What it costs

- CLI only, no JavaScript API in the README
- Ports marked's semantics rather than strict CommonMark

## Problems with the evidence

- The markast numbers come from an in-process Rust benchmark binary, not from the npm CLI users run
- Outputs are not normalized for equality in the benchmark
- 158 marked snapshot cases still differ (89.4% snapshot compat)

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> `markast` is a Rust Markdown renderer distributed through npm.
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> By default it outputs HTML fragments like `marked`.
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | `markast` runtime compat | current `marked@17.0.4` runtime | 1479 | 6 | 99.6% |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> - `markast` through an in-process Rust benchmark binary
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> `pulldown-cmark` is included as a throughput ceiling reference.
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> Benchmark date: 2026-03-13
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> Environment: Apple M4 | darwin 24.6.0 (arm64) | Node 22.22.1 | Rust rustc 1.93.0 (254b59607 2026-01-19)
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | Comparable Corpus | 1485 | 88.9 KiB | 4 | 12 | All 1485 comparable parser-output cases from vendored marked specs |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | Comparable Corpus | markast (Rust) | 4.41 | 4.41 | 336770.0 | 19.69 | 1.90x | | Comparable Corpus | pulldown-cmark (Rust) | 1.23 | 1.20 | 1206282.9 | 70.52 | 6.80x | | Comparable Corpus | marked (JS) | 8.37 | 8.37 | 177508.4 | 10.38 | 1.00x | | Comparable Corpus | markdown-it (JS) | 6.94 | 6.90 | 213845.0 | 12.50 | 1.20x |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | Marked Fixtures | markast (Rust) | 3.24 | 3.17 | 47214.0 | 17.56 | 1.41x |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | CommonMark Core | markast (Rust) | 1.23 | 1.20 | 529408.8 | 11.55 | 1.62x |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | README.md | pulldown-cmark (Rust) | 0.05 | 0.05 | 21819.0 | 153.79 | 8.71x |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | CommonMark Core | pulldown-cmark (Rust) | 0.52 | 0.51 | 1258143.2 | 27.46 | 3.85x |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> Outputs are not normalized for semantic equality
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> | `markast` snapshot compat | vendored fixture/spec snapshots | 1327 | 158 | 89.4% |
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/README.md)

> license = "MIT"
>
> — [github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec924…](https://github.com/ericyangpan/markast/blob/60d85897e043f67761792f5fa3ec9243e2812198/Cargo.toml)

</details>
