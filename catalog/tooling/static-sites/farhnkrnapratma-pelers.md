# pelers (@farhnkrnapratma/pelers: Rust port of the Pele Mermaid-to-SVG renderer, napi-rs and wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust port of the Pele Mermaid renderer: 2.2-2.4x faster than Pele on the server, but the 265x over Mermaid in the browser is Pele's design, since the wasm build ties the JS original.

| | |
|---|---|
| **Beats** | mermaid 12.3.0 rendering in Chrome (the standard Mermaid renderer), and pele 1.13.0, the JavaScript renderer by kepano that pelers ports |
| **Claimed result** | 631-diagram corpus: native addon 2.4× (Bun) and 2.2× (Node) faster than Pele; Chrome wasm 264.68x faster than mermaid 12.3.0 but 1.04x vs Pele (fast build) and 0.70x (small build) |
| **Workload** | Rendering 631 Mermaid sources across 33 diagram types to SVG |
| **Metric** | median render time per source, summed over the corpus |
| **Toolchain** | Bun 1.4.5, Node v26.11.1, Chrome 158.0.8127.36; addon built with profile-guided optimization; pele 1.13.0, mermaid 12.3.0 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Native addon for Node.js and Bun on Linux (x64, arm64, armv7, ppc64le, s390x, riscv64), macOS and Windows; WebAssembly for browsers; Rust crate and CLI |
| **Install** | npm install @farhnkrnapratma/pelers |
| **Links** | [repository](https://github.com/farhnkrnapratma/pelers) · [documentation](https://www.npmjs.com/package/@farhnkrnapratma/pelers) · [benchmark](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md) |

## Verdict

The "two orders of magnitude faster than Mermaid" (264.68x in Chrome over 631 diagrams) is real, but it is not a Rust gain. In the same table the JavaScript Pele it was ported from runs at 0.0985 ms per diagram against pelers-wasm's 0.0951 (1.04x), and the small wasm build is slower than Pele (0.70x). The gain over Mermaid comes from Pele's DOM-free layout design. Rust itself adds 2.2x to 2.4x over Pele only as a native addon on the server, with some diagram types slower in the worst case (0.60x).

**Why tier C:** Benchmark runner, corpus and full per-type results are committed with runtime versions (Bun 1.4.5, Node v26.11.1, Chrome 158) and method (median of 5 passes), but no CPU or OS is stated. First-party.

## Use it when

- You render Mermaid diagrams server-side in Node or Bun and Pele's output is acceptable
- You need a Rust library or CLI for Mermaid-like diagrams

## Skip it when

- You render in the browser: Pele's JS is as fast and smaller
- You need pixel-identical output to Mermaid itself, which Pele does not aim for

## How it is fast

Like Pele, it lays out diagrams with its own text metrics and geometry instead of rendering through a browser DOM as Mermaid does, which accounts for the gap to Mermaid. On the server, native Rust with PGO removes JS allocation and JIT costs for another 2.2-2.4x over Pele.

## What it costs

- Native addon or wasm module instead of a pure-JS package

## Problems with the evidence

- No CPU or OS stated
- Alpha API
- Output matches Pele, not Mermaid

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **Fast**: about 2.2 to 2.4 times faster than Pele on the server, and two orders of magnitude faster than Mermaid in the browser
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/README.md)

> | Bun, native addon          | 2.4×    |            | | Node.js, native addon      | 2.2×    |            | | Chrome, WebAssembly fast   | 1.0×    | 265×       | | Chrome, WebAssembly small  | 0.7×    | 180×       |
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/README.md)

> Corpus: 631 sources (bench/corpus.json). Official packages: pele 1.13.0, mermaid 12.3.0. Times are medians of 5 passes of at least 25 ms per source.
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md)

> | **all** | 631 | 615/631 | 0.0951 | 0.0985 | 25.1721 | 1.04x | 0.32x | 264.68x | 20.20x |
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md)

> | **all** | 631 | 615/631 | 0.1405 | 0.0985 | 25.1721 | 0.70x | 0.24x | 179.11x | 15.27x |
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md)

> | **all** | 631 | 615/631 | 0.0561 | 0.1246 | 2.22x | 0.60x |
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md)

> ## Browser: WebAssembly in Chrome/158.0.8127.36, fast build (pelers)
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/bench/results.md)

> "license": "MIT OR Apache-2.0"
>
> — [github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d…](https://github.com/farhnkrnapratma/pelers/blob/1c11677f58ed270a413c391a229d73b2fe86a786/package.json)

</details>
