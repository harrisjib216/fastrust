# OXVG (SVG optimiser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust SVG optimiser modelled on SVGO's defaults; 30-53x faster per file than SVGO in the author's single run, partly from processing files in parallel.

| | |
|---|---|
| **Beats** | SVGO 4.0.0 with its default preset, run on Node.js and on Bun |
| **Claimed result** | "up to 50x faster" than SVGO. Average time per file, W3C SVG 1.1 suite (1139 files): SVGO 4.0.0 on Node 6.0 ms, on Bun 4.9 ms, SVGCleaner 0.9.6 2.5 ms, OXVG 0.2 ms; Oxygen icon theme (5093 files): 196.5, 160.0, 5.5 and 3.7 ms. 30x and 53x against SVGO on Node (ratios derived from page data). |
| **Workload** | Optimising whole directories with default presets: oxvg optimise -r, svgo -f -r in one Node or Bun process, svgcleaner once per file through nushell par-each; total time divided by file count. |
| **Metric** | average time per file |
| **Toolchain** | Release build; rustc not stated |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CLI binary, Cargo, Node.js (@oxvg/napi) and WebAssembly |
| **Install** | cargo install oxvg |
| **Links** | [repository](https://github.com/noahbald/oxvg) · [documentation](https://docs.rs/oxvg) · [benchmark](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md) |

## Verdict

In the author's single run OXVG averaged 0.2 ms per file against SVGO's 6.0 ms on the W3C suite (30x) and 3.7 ms against 196.5 ms on the Oxygen icons (53x), consistent with 'up to 50x'. But OXVG walks directories with a parallel walker while SVGO runs in one single-threaded Node process, svgcleaner (also Rust, run in parallel) was within 1.5x of OXVG on the icons, and no machine is named.

**Why tier C:** First-party; the commands are on the wiki page, but it is a single run with no hardware, OS or rustc version, and the numbers are only in chart source.

## Use it when

- Optimising large icon sets or asset directories in CI where SVGO time adds up
- You want SVGO-like optimisation from Rust, Node or WASM

## Skip it when

- You depend on SVGO plugins whose behaviour OXVG doesn't match; the README says it isn't a 1-for-1 replacement
- Package size matters: the Node build is 11.5MB against SVGO's 1.45MB

## How it is fast

Native Rust parsing and optimisation passes with no Node startup or garbage collector, and a parallel directory walker (the ignore crate's build_parallel) that optimises several files at once.

## What it costs

- Much larger binaries and packages than SVGO
- Output size was level with SVGO on the Oxygen icons and slightly smaller on the W3C suite

## Problems with the evidence

- Single run with no machine stated; the page says the results are not statistically pure
- OXVG processes files in parallel while SVGO runs single-threaded, so part of the ratio is core count
- svgcleaner, another Rust tool, was close to OXVG on the Oxygen icons (5.5 vs 3.7 ms)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> It can run [up to 50x faster](https://github.com/noahbald/oxvg/wiki/Benchmarks), especially on larger file-sets.
>
> — [github.com/noahbald/oxvg/blob/e4739bad558a5e12ee3d58380744f55b13eb0…](https://github.com/noahbald/oxvg/blob/e4739bad558a5e12ee3d58380744f55b13eb05ee/readme.md)

> title "Average cleaning time (ms) in W3C SVG 1.1 TestSuite"
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> x-axis ["SVGO 4.0.0 (Node)", "SVGO 4.0.0 (Bun)", "SVGCleaner 0.9.6", OXVG]
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> bar [6.0, 4.9, 2.5, 0.2]
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> title "Average cleaning time (ms) in Oxygen icon theme"
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> bar [196.5, 160.0, 5.5, 3.7]
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> # NOTE: There are 1139 w3c files and 5093 oxygen files
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> These results are not statistically pure; they are based off a single run of the commands specified above.
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> | OXVG         | Binary, Cargo, Node, Wasm | 19.8MB        | 11.5MB      | 17.8MB          |
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> | SVGO         | Node, Web                 | N/A           | 1.45MB      | 0.8MB           |
>
> — [raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md](https://raw.githubusercontent.com/wiki/noahbald/oxvg/Benchmarks.md)

> .build_parallel()
>
> — [github.com/noahbald/oxvg/blob/e4739bad558a5e12ee3d58380744f55b13eb0…](https://github.com/noahbald/oxvg/blob/e4739bad558a5e12ee3d58380744f55b13eb05ee/crates/oxvg/src/walk.rs)

</details>
