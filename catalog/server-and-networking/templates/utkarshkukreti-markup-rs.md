# markup.rs (define! macro templates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Haml-style templates compiled by a Rust macro, with no unsafe code; 16x-33x faster than Tera, but no longer the second-fastest engine its README claims.

| | |
|---|---|
| **Beats** | Tera 1.20.1 and Handlebars 6.4.1 in askama-rs/template-benchmark's June 2026 run; Tera from git in template-benchmarks-rs's March 2023 run, the benchmark markup's README cites. Tera 2, released 2026-06-26, has not been measured. |
| **Claimed result** | askama-rs/template-benchmark, mean render time, markup 0.16.0 vs Tera 1.20.1: big table 71.865 µs vs 1.1538 ms (16.1x), teams 115.69 ns vs 3.8678 µs (33.4x); faster compiled engines: big table vy 28.489 µs, sailfish 32.349 µs, askama 0.15.6 70.487 µs; teams sailfish 75.273 ns, vy 98.274 ns, hypertext 103.46 ns, askama 109.41 ns (ratios derived from page data). template-benchmarks-rs (rustc 1.68.0, M1 Pro): big table 55.928 µs vs Sailfish 17.711 µs and Tera 857.40 µs; teams 134.39 ns vs Sailfish 90.015 ns, Maud 124.53 ns and Tera 3.0062 µs (15.3x and 22.4x vs Tera, ratios derived from page data) |
| **Workload** | 'Big table' (a 100x100 HTML table of integers) and 'teams' (four teams with an optional class attribute and escaped strings), rendered into a reused String; Tera parses once and builds its Context with serde on every render. Criterion, 500 samples, 60 s per engine in the 2026 suite. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, pinned to one core with taskset. 2023 run: MacBook Pro 16 (2021), M1 Pro. |
| **OS** | Linux (GitHub Actions runner); the 2023 run does not state its OS |
| **Toolchain** | Stable rustc at run time (version not recorded), cargo update before building, default bench profile (no LTO), markup built with its itoa feature. 2023 run: rustc 1.68.0, cargo bench, git dependencies pinned by Cargo.lock. |
| **Measured** | 2026-06 |
| **Last commit** | 2026-01-24 |
| **Platforms** | Any Rust target |
| **Install** | cargo add markup (add --features itoa for faster integer formatting) |
| **Links** | [repository](https://github.com/utkarshkukreti/markup.rs) · [documentation](https://docs.rs/markup) · [benchmark](https://askama-rs.github.io/template-benchmark/) |

## Verdict

Against the runtime engines the speed holds: markup 0.16.0 rendered a 100x100 table 16x faster than Tera and a small page 33x faster. But the README's ranking claim, 'the second fastest overall' in template-benchmarks-rs, was true in that suite's last run only for the big table (on teams it was third, behind sailfish and maud), and in the current 17-engine suite markup is fourth on the table and fifth on teams among compiled engines.

**Why tier B:** Both suites are run by askama maintainers, not markup's author, with public code; the current one records no CPU model or rustc version, and the 2023 one is old.

## Use it when

- You want compiled, type-checked templates with a terse Haml/Pug-like syntax and a crate that contains no unsafe code
- Templates ship with the binary and rendering cost matters, for example on a busy server-rendered site

## Skip it when

- You picked it for being the second-fastest engine: sailfish, vy, hypertext and askama were faster in the current suite
- Templates must be edited without a rebuild, or are written by people who work in plain HTML or Jinja

## How it is fast

markup::define! parses the template at compile time and generates a struct with a Render implementation that writes into any fmt::Write: adjacent static text is merged into single write_str calls and dynamic values are escaped as they are written, with no parser or context map at run time. to_string() pre-sizes its String from the template's literal length, and with the itoa feature integers skip the fmt machinery.

## What it costs

- Compiled templates: changes need a rebuild, no hot reload, and the define! macro adds compile time
- Its own macro syntax rather than HTML or Jinja, so existing templates must be rewritten
- A single-maintainer crate with occasional releases (0.16.0 in January 2026)

## Problems with the evidence

- The README's ranking comes from template-benchmarks-rs, whose last results are from March 2023 (rustc 1.68.0); the markup benchmark there was updated by markup's author
- The 2026 run date comes from the results site's Last-Modified header (2026-06-05); no CPU model or rustc version recorded, and dependencies were resolved with cargo update and no lockfile
- The suite enables markup's itoa feature, which pulls in the itoa crate (itself using unsafe), so the 'zero unsafe' build is not the one measured
- Tera 2.0 was released after the run and has no published numbers
- Two microbenchmarks only; markup's repository publishes no benchmark of its own

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> Blazing fast. The fastest in [this](https://github.com/djc/template-benchmarks-rs) benchmark among the ones which do not use unsafe code, the second fastest overall.
>
> — [github.com/utkarshkukreti/markup.rs/blob/41d541819a29230b7857ee1c59…](https://github.com/utkarshkukreti/markup.rs/blob/41d541819a29230b7857ee1c59cfd5816ad82076/README.md)

> Zero unsafe code.
>
> — [github.com/utkarshkukreti/markup.rs/blob/41d541819a29230b7857ee1c59…](https://github.com/utkarshkukreti/markup.rs/blob/41d541819a29230b7857ee1c59cfd5816ad82076/README.md)

> Mean 71.732 µs 71.865 µs 72.016 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/marku…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/markup%20v0.16.0/report/index.html)

> Mean 115.37 ns 115.69 ns 116.15 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/markup%20…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/markup%20v0.16.0/report/index.html)

> Mean 1.1523 ms 1.1538 ms 1.1556 ms
>
> — [askama-rs.github.io/template-benchmark/big_table%20(interpreted)/te…](https://askama-rs.github.io/template-benchmark/big_table%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 3.8628 µs 3.8678 µs 3.8762 µs
>
> — [askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%2…](https://askama-rs.github.io/template-benchmark/teams%20(interpreted)/tera%20v1.20.1/report/index.html)

> Mean 28.460 µs 28.489 µs 28.550 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/vy%20…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/vy%20v0.2.0/report/index.html)

> Mean 32.312 µs 32.349 µs 32.424 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailf…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 70.262 µs 70.487 µs 70.721 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/askam…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/askama%20v0.15.6/report/index.html)

> Mean 75.152 ns 75.273 ns 75.445 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 98.071 ns 98.274 ns 98.545 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/vy%20v0.2…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/vy%20v0.2.0/report/index.html)

> Mean 103.34 ns 103.46 ns 103.64 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/hypertext…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/hypertext%20v0.12.1/report/index.html)

> Mean 109.24 ns 109.41 ns 109.63 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/askama%20v0.15.6/report/index.html)

> markup = { version = "0.16", features = ["itoa"] }
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/markup/Cargo.toml)

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

> These results are from 2023-3-11 (rustc 1.68.0), running on an MacBook Pro 16 (2021) M1 Pro CPU.
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Markup        time:   [54.963 µs 55.928 µs 56.784 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Sailfish      time:   [17.695 µs 17.711 µs 17.729 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Tera          time:   [856.34 µs 857.40 µs 858.65 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Markup            time:   [133.69 ns 134.39 ns 135.14 ns]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Maud              time:   [124.09 ns 124.53 ns 125.07 ns]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Sailfish          time:   [89.921 ns 90.015 ns 90.100 ns]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Tera              time:   [3.0020 µs 3.0062 µs 3.0105 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

</details>
