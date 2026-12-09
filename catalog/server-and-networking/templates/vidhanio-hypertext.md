# hypertext (type-checked maud!/rsx! HTML macros)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Compile-time type-checked HTML macros (maud! and rsx! syntax); 16x-37x faster than Tera in the askama suite, mid-pack among compiled engines.

| | |
|---|---|
| **Beats** | Tera 1.20.1 and Handlebars 6.4.1 in askama-rs/template-benchmark's June 2026 run. Tera 2, released 2026-06-26, has not been measured. |
| **Claimed result** | askama-rs/template-benchmark, mean render time, hypertext 0.12.1 vs Tera 1.20.1: big table 73.148 µs vs 1.1538 ms (15.8x), teams 103.46 ns vs 3.8678 µs (37.4x); Handlebars 6.4.1 3.5731 ms and 5.2573 µs (48.8x, 50.8x). Other compiled engines: big table vy 28.489 µs, sailfish 32.349 µs, askama 0.15.6 70.487 µs, markup 71.865 µs, maud 85.627 µs; teams sailfish 75.273 ns, vy 98.274 ns, maud 125.14 ns (ratios derived from page data) |
| **Workload** | 'Big table' (a 100x100 HTML table of integers) and 'teams' (four teams with an optional class attribute and escaped strings), rendered into a reused String with hypertext's maud! macro; Tera parses once and builds its Context with serde on every render. Criterion, 500 samples, 60 s per engine. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, pinned to one core with taskset |
| **OS** | Linux (GitHub Actions runner) |
| **Toolchain** | Stable rustc at run time (version not recorded), cargo update before building, default bench profile (no LTO) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Any Rust target; no_std supported |
| **Install** | cargo add hypertext |
| **Links** | [repository](https://github.com/vidhanio/hypertext) · [documentation](https://docs.rs/hypertext) · [benchmark](https://askama-rs.github.io/template-benchmark/) |

## Verdict

The README's 'extremely fast' links to askama-rs/template-benchmark, where hypertext 0.12.1 rendered a 100x100 table 15.8x faster than Tera and a small page 37x faster, and was 49x-51x faster than Handlebars. It is not the fastest compiled engine: third on the small page (behind sailfish and vy) and fifth on the big table, where vy and sailfish were 2.3x-2.6x faster.

**Why tier B:** The suite is run by askama maintainers, not hypertext's author, with public template code for every engine; no CPU model or rustc version is recorded.

## Use it when

- You build HTML in Rust (for example htmx or server-rendered pages) and want element and attribute typos caught at compile time
- You are moving off a runtime engine such as Tera or Handlebars and template rendering shows up in profiles

## Skip it when

- You need the fastest compiled engine for large tables: vy and sailfish were 2.3x-2.6x faster on the big-table test
- Templates are edited by non-Rust developers or must change without a rebuild

## How it is fast

The maud!/rsx! macros check element and attribute names against a typed vocabulary at compile time and expand to code that pushes static strings and escaped values straight into a buffer. Rendering is lazy: the macro returns a value that renders into a caller-supplied Buffer, so nothing is parsed or looked up by name at run time and nested components can render into the same buffer instead of allocating intermediate Strings.

## What it costs

- Templates live in Rust macros, so every change needs a rebuild and the macros add compile time
- The type-checked vocabulary must be extended for custom elements or attributes (it ships htmx and Alpine.js support)

## Problems with the evidence

- The 2026 run date comes from the results site's Last-Modified header (2026-06-05); no CPU model or rustc version is recorded and dependencies were resolved with cargo update
- Two microbenchmarks only; hypertext's own repository publishes no benchmark
- Tera 2.0 was released after the run and has no published numbers

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> A blazing fast type checked HTML macro crate.
>
> — [github.com/vidhanio/hypertext/blob/745a0e93b8ac48cc3251e73856957f5a…](https://github.com/vidhanio/hypertext/blob/745a0e93b8ac48cc3251e73856957f5a54490bf0/README.md)

> [Extremely fast](https://github.com/askama-rs/template-benchmark#benchmark-results),   using lazy rendering to minimize allocation
>
> — [github.com/vidhanio/hypertext/blob/745a0e93b8ac48cc3251e73856957f5a…](https://github.com/vidhanio/hypertext/blob/745a0e93b8ac48cc3251e73856957f5a54490bf0/README.md)

> Mean 72.958 µs 73.148 µs 73.351 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/hyper…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/hypertext%20v0.12.1/report/index.html)

> Mean 103.34 ns 103.46 ns 103.64 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/hypertext…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/hypertext%20v0.12.1/report/index.html)

> Mean 1.1523 ms 1.1538 ms 1.1556 ms
>
> — [askama-rs.github.io/template-benchmark/big_table%20(interpreted)/te…](https://askama-rs.github.io/template-benchmark/big_table%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 3.8628 µs 3.8678 µs 3.8762 µs
>
> — [askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%2…](https://askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 3.5686 ms 3.5731 ms 3.5785 ms
>
> — [askama-rs.github.io/template-benchmark/big_table%20(interpreted)/ha…](https://askama-rs.github.io/template-benchmark/big_table%20(interpreted)/handlebars%20v6.4.1/report/index.html)

> Mean 5.2488 µs 5.2573 µs 5.2661 µs
>
> — [askama-rs.github.io/template-benchmark/teams%20(interpreted)/handle…](https://askama-rs.github.io/template-benchmark/teams%20(interpreted)/handlebars%20v6.4.1/report/index.html)

> Mean 28.460 µs 28.489 µs 28.550 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/vy%20…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/vy%20v0.2.0/report/index.html)

> Mean 32.312 µs 32.349 µs 32.424 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailf…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 70.262 µs 70.487 µs 70.721 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.15.6/report/index.html)

> Mean 71.732 µs 71.865 µs 72.016 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/marku…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/markup%20v0.16.0/report/index.html)

> Mean 85.371 µs 85.627 µs 85.889 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/maud%…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/maud%20v0.27.0/report/index.html)

> Mean 75.152 ns 75.273 ns 75.445 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 98.071 ns 98.274 ns 98.545 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/vy%20v0.2…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/vy%20v0.2.0/report/index.html)

> Mean 125.01 ns 125.14 ns 125.37 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/maud%20v0…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/maud%20v0.27.0/report/index.html)

> hypertext = "0.12"
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/hypertext/Cargo.toml)

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

</details>
