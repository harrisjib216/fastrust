# MiniJinja (runtime Jinja2 engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Runtime Jinja2 engine with few dependencies; renders small pages 1.45x-1.8x faster than Tera and parses templates 15x faster, but is level with Tera on large loops.

| | |
|---|---|
| **Beats** | Tera 1.20 (and Handlebars 6): Tera 1.20.0 and Handlebars 6.3.2 in MiniJinja's own comparison suite, Tera 1.20.1 and Handlebars 6.4.1 in askama-rs/template-benchmark's June 2026 run. Tera 2, released 2026-06-26, is in neither. |
| **Claimed result** | MiniJinja suite: cmp_render 2.2380 µs vs Tera 4.0863 µs (1.8x) and Handlebars 5.1459 µs (2.3x); cmp_compile 2.4629 µs vs Tera 37.389 µs (15.2x) and Handlebars 35.781 µs (ratios derived from page data). askama-rs/template-benchmark, mean render time, MiniJinja 2.20.0 vs Tera 1.20.1: teams 2.6695 µs vs 3.8678 µs (1.45x), big table 1.1962 ms vs 1.1538 ms (0.96x); Handlebars 6.4.1 5.2573 µs and 3.5731 ms; askama 0.15.6 109.41 ns and 70.487 µs (ratios derived from page data) |
| **Workload** | MiniJinja suite: cmp_render renders one page (nav loop, six items through the upper filter, an included footer) from a fresh serde context per iteration; cmp_compile parses the page and footer templates. askama-rs suite: 'big table' (100x100 table of integers) and 'teams' (four teams, an if condition, escaped strings), rendered into a reused Vec<u8> with MiniJinja's speedups feature on; Tera builds its Context with serde on every render. |
| **Metric** | time |
| **Hardware** | MiniJinja suite: MacBook Pro (Apple M5 Max). askama-rs suite: GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, pinned to one core with taskset. |
| **OS** | macOS for the MiniJinja suite (implied, not stated); Linux on GitHub Actions for the askama-rs suite |
| **Toolchain** | MiniJinja suite: cargo bench -p benchmarks --bench comparison with MiniJinja at 3.0.0-alpha.3 from the workspace and Tera and Handlebars from Cargo.lock, rustc version not stated. askama-rs suite: stable rustc at run time (version not recorded), cargo update before building, default bench profile (no LTO). |
| **Measured** | 2026-10-06 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Any Rust target including wasm32; MSRV 1.70 |
| **Install** | cargo add minijinja (add --features speedups for faster escaping and number formatting) |
| **Links** | [repository](https://github.com/mitsuhiko/minijinja) · [documentation](https://docs.rs/minijinja) · [benchmark](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md) |

## Verdict

MiniJinja's README promises only 'decent runtime performance', and its own suite has it rendering a page 1.8x faster than Tera and parsing templates 15x faster. The independent suite agrees on a small page (1.45x faster than Tera, 2x faster than Handlebars) but has it level with Tera on a 100x100 table, where Tera was 4% faster. It is a better runtime engine than Tera, not a faster class of engine: compiled engines are 15x to 50x faster on the same pages.

**Why tier B:** askama-rs/template-benchmark is run by another engine's maintainers with public code and per-engine Criterion reports; MiniJinja's own suite states the machine (Apple M5 Max) but not the rustc version.

## Use it when

- Templates are loaded or edited at run time, supplied by users, or must hot-reload, so a compiled engine is not an option
- You want Jinja2 semantics close to Python's (MiniJinja is by Jinja2's author) with few dependencies
- You compile many templates at run time, where its 15x cheaper parsing matters more than render speed

## Skip it when

- Templates are fixed at build time and rendering speed matters: compiled engines such as askama or sailfish were 15x-50x faster in the same suite
- Your pages are dominated by large loops over plain data, where it measured level with Tera

## How it is fast

Templates compile to a compact bytecode run by a small stack VM rather than an AST walk, and parsing is a hand-written lexer and parser, which helps make compiling a template about 15x cheaper than with Tera's pest-based parser in MiniJinja's suite. Values are a small reference-counted enum, so loops and attribute lookups clone pointers rather than data, and the speedups feature swaps in v_htmlescape's SIMD HTML escaping plus itoa and zmij for number formatting.

## What it costs

- Still a runtime engine: template errors appear at render time, not at compile time, and every render pays for value lookups and dynamic typing
- The speedups feature adds dependencies, and the fast paths use unsafe code
- Its value model is dynamic, so Rust types are converted through serde or the Object trait rather than accessed directly

## Problems with the evidence

- MiniJinja's own suite is first-party, benchmarks a 3.0 alpha against Tera 1.20.0 from its lockfile, and does not state the rustc version; the run date (2026-10-06) is from git history
- The independent run measured MiniJinja 2.20.0 with the speedups feature; MiniJinja 3.x, now current, is not in it. Its run date comes from the results site's Last-Modified header (2026-06-05)
- Tera 2.0, a rewrite released 2026-06-26, has no published numbers in either suite
- Microbenchmarks of one or two small templates; no inheritance-heavy or I/O-bound workloads
- Tera and MiniJinja render from a serde view of the input, so part of the measured cost is context conversion rather than template execution

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> Minimal dependencies, reasonable compile times and [decent runtime performance](https://github.com/mitsuhiko/minijinja/tree/main/benchmarks#comparison-results)
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/README.md)

> These are the latest results run on a MacBook Pro (Apple M5 Max) with:
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_compile/handlebars  time:   [35.652 µs 35.781 µs 35.932 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_compile/minijinja   time:   [2.4564 µs 2.4629 µs 2.4714 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_compile/tera        time:   [37.050 µs 37.389 µs 37.781 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/handlebars   time:   [5.1375 µs 5.1459 µs 5.1541 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/minijinja    time:   [2.2309 µs 2.2380 µs 2.2464 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/tera         time:   [4.0690 µs 4.0863 µs 4.1083 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> tera = "1.20.0"
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/Cargo.toml)

> let ctx = black_box(tera::Context::from_serialize(Context::default()).unwrap());
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/benches/comparison.rs)

> Mean 1.1955 ms 1.1962 ms 1.1970 ms
>
> — [askama-rs.github.io/template-benchmark/big_table%20(interpreted)/mi…](https://askama-rs.github.io/template-benchmark/big_table%20(interpreted)/minijinja%20v2.20.0/report/index.html)

> Mean 2.6673 µs 2.6695 µs 2.6734 µs
>
> — [askama-rs.github.io/template-benchmark/teams%20(interpreted)/miniji…](https://askama-rs.github.io/template-benchmark/teams%20(interpreted)/minijinja%20v2.20.0/report/index.html)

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

> Mean 70.262 µs 70.487 µs 70.721 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.15.6/report/index.html)

> Mean 109.24 ns 109.41 ns 109.63 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20v0.15.6/report/index.html)

> minijinja = { version = "2", default-features = false, features = ["serde", "speedups"] }
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/minijinja/Cargo.toml)

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

</details>
