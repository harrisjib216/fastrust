# SwiftTeX (swifttex-wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (WebAssembly)` · `MIT` · 🟡 stale

> Rust/WASM LaTeX math renderer whose 'up to 5x faster than KaTeX' rests on three rounded guesses, with no benchmark code.

| | |
|---|---|
| **Beats** | KaTeX (the standard fast JavaScript LaTeX math renderer) |
| **Claimed result** | x^2 <0.1ms vs ~0.5ms; \frac{x^2}{\sqrt{y}} <0.5ms vs ~1ms; \sum_{i=0}^{n} \frac{x_i}{\sigma} <1ms vs ~2ms; headline 'Up to 5x faster than KaTeX for complex equations' |
| **Workload** | Rendering three short LaTeX expressions (SwiftTeX to SVG) |
| **Metric** | milliseconds per expression (approximate) |
| **Last commit** | 2026-06-14 |
| **Platforms** | WebAssembly in browsers and Node.js |
| **Install** | npm install swifttex-wasm |
| **Links** | [repository](https://github.com/LikhinMN/swifttex) · [documentation](https://www.npmjs.com/package/swifttex-wasm) · [benchmark](https://github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852eafebcf/README.md) |

## Verdict

The 'up to 5x faster than KaTeX for complex equations' claim rests on a three-row table of rounded guesses (<0.1ms vs ~0.5ms) with no benchmark code, machine or versions in the repository. The table contradicts the claim: the largest ratio is on the simplest expression, x^2, and the most complex row is about 2x. It also compares SVG rendering with KaTeX, which outputs HTML and MathML, not SVG.

**Why tier D:** Approximate, unsourced numbers; no benchmark script, hardware or KaTeX version.

## Skip it when

- You need a measured speedup over KaTeX: none is published
- You need KaTeX's breadth of supported commands and HTML output

## How it is fast

A Rust lexer, parser and layout engine using KaTeX font metrics, compiled to WebAssembly and emitting SVG or MathML. No measurement in the repository shows whether this beats KaTeX's JavaScript.

## What it costs

- WebAssembly module load before the first render

## Problems with the evidence

- No benchmark harness, hardware, KaTeX version or date
- The table's biggest ratio is on x^2, the opposite of 'for complex equations'
- KaTeX does not render SVG, so the outputs being compared differ

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> - **Blazing Fast**: Up to 5x faster than KaTeX for complex equations thanks to WebAssembly.
>
> — [github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852…](https://github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852eafebcf/README.md)

> | `x^2`                             | **<0.1ms**   | ~0.5ms | | `\frac{x^2}{\sqrt{y}}`            | **<0.5ms**   | ~1ms   | | `\sum_{i=0}^{n} \frac{x_i}{\sigma}` | **<1ms**     | ~2ms   |
>
> — [github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852…](https://github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852eafebcf/README.md)

> Below are benchmark comparisons for common expressions rendered to SVG:
>
> — [github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852…](https://github.com/LikhinMN/swifttex/blob/7755cf1ebe1dc7a38e21812f4bc2c5852eafebcf/README.md)

> htmlAndMathml: Outputs HTML for visual rendering and includes MathML for accessibility. This is the default.
>
> — [katex.org/docs/options](https://katex.org/docs/options)

</details>
