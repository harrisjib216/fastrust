# askama (compiled Jinja templates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Jinja-syntax templates compiled to Rust at build time; 16x-35x faster than Tera in its maintainers' suite and 5x in MiniJinja's, but not the fastest compiled engine.

| | |
|---|---|
| **Beats** | Tera 1.20.1 and Handlebars 6.4.1 in askama-rs/template-benchmark's June 2026 run; Tera 1.20 in MiniJinja's comparison suite (October 2026 refresh). Tera 2, released 2026-06-26, has not been measured. |
| **Claimed result** | askama-rs/template-benchmark, mean render time vs Tera 1.20.1: askama 0.15.6 big table 70.487 µs vs 1.1538 ms (16.4x), teams 109.41 ns vs 3.8678 µs (35.4x); askama main at 229e8bbd (0.16.0) 200.71 µs and 209.73 ns (5.7x, 18.4x); sailfish 0.10.2 32.349 µs and 75.273 ns (ratios derived from page data). MiniJinja comparison suite, cmp_render: askama 0.12.1 819.78 ns, rinja 0.3.5 565.36 ns, Tera 4.0863 µs, MiniJinja 2.2380 µs (askama 5.0x and rinja 7.2x vs Tera, ratios derived from page data) |
| **Workload** | askama-rs/template-benchmark: 'big table' (100x100 HTML table of integers) and 'teams' (four teams with an if condition and escaped strings) rendered into a reused String, Criterion with 500 samples and 60 s per engine; Tera builds its context from the input with serde on every render. MiniJinja's cmp_render: one page with an included footer, a nav list and six items needing escaping, rendered from a fresh context each iteration. |
| **Metric** | time |
| **Hardware** | askama-rs suite: GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, pinned to one core with taskset. MiniJinja suite: MacBook Pro (Apple M5 Max). |
| **OS** | Linux (GitHub Actions runner); macOS for the MiniJinja suite (not stated, implied by the MacBook Pro) |
| **Toolchain** | askama-rs suite: stable rustc at run time (version not recorded), cargo update before building, default bench profile (no LTO). MiniJinja suite: cargo bench -p benchmarks --bench comparison, rustc version not stated. |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target, including no_std with alloc; MSRV 1.88 |
| **Install** | cargo add askama |
| **Links** | [repository](https://github.com/askama-rs/askama) · [documentation](https://docs.rs/askama) · [benchmark](https://askama-rs.github.io/template-benchmark/) |

## Verdict

Against Tera the claim holds by a wide margin: askama 0.15.6 rendered a 100x100 table 16x faster and a small page 35x faster in its maintainers' suite, and MiniJinja's own suite has askama 0.12.1 5x faster than Tera. But 'optimal performance' overstates it among compiled engines (sailfish was 2.2x faster on the table), and the askama main build from the 0.16.0 release measured 2.8x slower on the table and 1.9x slower on teams than 0.15.6 in the same run, with no published numbers for the current 0.16.1.

**Why tier B:** The headline numbers come from a suite maintained by an askama maintainer (first-party); MiniJinja's comparison, run by a competing engine's author on an Apple M5 Max, independently confirms the direction, though with an old askama 0.12.1.

## Use it when

- You want Jinja syntax with inheritance, macros and filters, checked against your types at compile time
- You are replacing Tera in a server whose templates ship with the binary, as docs.rs and rustdoc did
- You render with .render(), .render_into() or .write_into(); the book warns .to_string() and format!() are much slower

## Skip it when

- Templates must be reloaded at run time or are provided by users: use MiniJinja or Tera
- Raw rendering speed is the only criterion: sailfish and vy were faster in the same suite
- You need full Jinja dynamism (checking arbitrary variables, i18n at run time) that a compile-time model cannot express

## How it is fast

A derive macro parses the Jinja template at compile time and generates a render_into function for the context struct, so rendering is static writes of literal text and direct field accesses with no AST walk, no context map and no serde conversion. The output is pre-reserved from a compile-time size hint, integers go through itoa, and the FastWritable trait lets built-in and custom types write without fmt::Display's dynamic dispatch.

## What it costs

- Compiled templates: no hot reload, every template change is a rebuild, and the derive macro adds compile time (the book suggests opt-level 3 for askama_derive in dev builds)
- Templates can only use what is known at compile time, so some Jinja features are not implementable
- Adding a variable to a template means changing the Rust context struct, and template type errors surface as Rust compile errors

## Problems with the evidence

- The main comparison suite is maintained by askama maintainer René Kijewski; the run date comes from the results site's Last-Modified header (2026-06-05)
- The suite pins askama 0.15; its git build of 0.16.0 was 2.8x slower on big table and 1.9x slower on teams than 0.15.6, and no newer run covers 0.16.1
- No CPU model or rustc version recorded for the CI run; dependencies resolved by cargo update with no lockfile
- MiniJinja's suite still uses askama 0.12.1 (2023) and rinja 0.3.5, versions that predate the askama/rinja merge
- Tera 2.0 (a rewrite) was released after the June run and is not in either suite

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> Template code is compiled into your crate for optimal performance
>
> — [github.com/askama-rs/askama/blob/11abfcee51a06dace8a6c23d354f8b9aa1…](https://github.com/askama-rs/askama/blob/11abfcee51a06dace8a6c23d354f8b9aa1a69fa5/README.md)

> On average, expect `.to_string()` to be 100% to 200% slower than `.render()`.
>
> — [github.com/askama-rs/askama/blob/11abfcee51a06dace8a6c23d354f8b9aa1…](https://github.com/askama-rs/askama/blob/11abfcee51a06dace8a6c23d354f8b9aa1a69fa5/book/src/performance.md)

> Mean 70.262 µs 70.487 µs 70.721 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.15.6/report/index.html)

> Mean 109.24 ns 109.41 ns 109.63 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20v0.15.6/report/index.html)

> big_table (compiled)/askama v0.16.0 (git-229e8bbd)
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.16.0%20(git-229e8bbd)/report/index.html)

> Mean 200.18 µs 200.71 µs 201.24 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.16.0%20(git-229e8bbd)/report/index.html)

> Mean 209.26 ns 209.73 ns 210.32 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20v0.16.0%20(git-229e8bbd)/report/index.html)

> Mean 1.1523 ms 1.1538 ms 1.1556 ms
>
> — [askama-rs.github.io/template-benchmark/big_table%20(interpreted)/te…](https://askama-rs.github.io/template-benchmark/big_table%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 3.8628 µs 3.8678 µs 3.8762 µs
>
> — [askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%2…](https://askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 32.312 µs 32.349 µs 32.424 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailf…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 75.152 ns 75.273 ns 75.445 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%20v0.10.2/report/index.html)

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

> askama = "0.15"
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/askama/Cargo.toml)

> askama = { version = "*", git = "https://github.com/askama-rs/askama", branch = "main" }
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/askama_git/Cargo.toml)

> These are the latest results run on a MacBook Pro (Apple M5 Max) with:
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/askama       time:   [817.13 ns 819.78 ns 822.49 ns]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/minijinja    time:   [2.2309 µs 2.2380 µs 2.2464 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/rinja        time:   [562.52 ns 565.36 ns 568.93 ns]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> cmp_render/tera         time:   [4.0690 µs 4.0863 µs 4.1083 µs]
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/README.md)

> askama = "0.12.1"
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/Cargo.toml)

> rinja = "0.3.5"
>
> — [github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d1…](https://github.com/mitsuhiko/minijinja/blob/8fcdab5be1c6aaecacd256bf7ea77d14423b693c/benchmarks/Cargo.toml)

> Since it's converted into Rust code, it's MUCH faster at runtime compared to tera.
>
> — [blog.guillaume-gomez.fr/articles/2024-07-31+docs.rs+switching+jinja…](https://blog.guillaume-gomez.fr/articles/2024-07-31+docs.rs+switching+jinja+template+framework+from+tera+to+rinja)

> No hot-reloading (at least not without recompiling).
>
> — [blog.guillaume-gomez.fr/articles/2024-07-31+docs.rs+switching+jinja…](https://blog.guillaume-gomez.fr/articles/2024-07-31+docs.rs+switching+jinja+template+framework+from+tera+to+rinja)

</details>
