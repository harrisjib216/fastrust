# upon (template engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Small runtime template engine with configurable delimiters; renders about 3.5x faster than Tera and 9x faster than Handlebars in its criterion plots.

| | |
|---|---|
| **Beats** | Tera 1.20.0 and Handlebars 6.3.0 (runtime-parsed template engines); MiniJinja, Liquid and TinyTemplate also measured |
| **Claimed result** | Render about 1.0 ms vs Tera about 3.7 ms and Handlebars about 9.0 ms, behind TinyTemplate about 0.68 ms and ahead of MiniJinja about 1.6 ms (read from the violin plots, derived from page data); compile about 0.10 ms vs Tera about 1.0 ms (also derived from page data) |
| **Workload** | Compiling and rendering the same benchmark template (and a variant with functions/filters) in each engine |
| **Metric** | Average time per iteration (criterion) |
| **Hardware** | Apple M2 Max, 32 GB RAM |
| **OS** | macOS 15.2 |
| **Toolchain** | Rust 1.84.1 |
| **Measured** | 2025-02 |
| **Last commit** | 2026-07-25 |
| **Platforms** | Any (pure Rust, MSRV 1.66) |
| **Install** | cargo add upon |
| **Links** | [repository](https://github.com/rossmacarthur/upon) · [documentation](https://docs.rs/upon) · [benchmark](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md) |

## Verdict

upon's criterion violin plots (M2 Max, macOS 15.2, Rust 1.84.1) put its render time at about 1.0 ms against about 3.7 ms for Tera and about 9.0 ms for Handlebars, and it also compiles templates about 10x faster than Tera. It is not the fastest engine: TinyTemplate renders in about 0.68 ms and MiniJinja is close at about 1.6 ms, so the claim of 'decent runtime performance' is accurate and the win is specifically over the two common defaults.

**Why tier D:** First-party criterion benchmarks with host, Rust version and competitor versions stated, but the results are published only as violin-plot SVGs; the values here are read off the plot geometry.

## Use it when

- Runtime-loaded templates where Tera or Handlebars is the bottleneck
- You need custom delimiters and few dependencies

## Skip it when

- You need Jinja-style expressions, inheritance and macros: use MiniJinja or Tera
- Templates known at compile time: Askama-style compiled templates are faster still

## How it is fast

Templates are compiled once into a flat instruction list (an Instr enum) that a small stack-based renderer walks, and the template language is deliberately limited (no arbitrary expressions), which keeps both compilation and rendering simple.

## What it costs

- No arbitrary expressions or template inheritance
- Smaller ecosystem than Tera or Handlebars

## Problems with the evidence

- Values read from SVG plot geometry, not published as numbers
- Benchmarked upon 0.9.0; current release is 0.11.0
- TinyTemplate is faster for rendering

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - Minimal dependencies and decent runtime performance
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> Performance was also a concern for me, template engines like [Handlebars] and [Tera] have a lot of features but can be up to five to seven times slower to render than engines like [TinyTemplate].
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> - [handlebars](https://crates.io/crates/handlebars) v6.3.0
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> - [tera](https://crates.io/crates/tera) v1.20.0
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> - Apple M2 Max - 32 GB RAM - macOS 15.2 - Rust 1.84.1
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> Benchmarking was done using [criterion](https://crates.io/crates/criterion).
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/README.md)

> Time taken to render template
>
> — [github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17…](https://github.com/rossmacarthur/upon/blob/9361a3da0341a69c7e700cd50e61cd17f8612246/benches/results/render.svg)

</details>
