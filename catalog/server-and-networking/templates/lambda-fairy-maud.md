# maud (html! macro templates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> HTML templates written as a Rust macro DSL; renders 13.5x-31x faster than Tera in an independent suite, though mid-pack among compiled engines.

| | |
|---|---|
| **Beats** | Tera 1.20.1 and Handlebars 6.4.1 in askama-rs/template-benchmark's June 2026 run; Tera from git in template-benchmarks-rs's March 2023 run. Tera 2, released 2026-06-26, has not been measured. |
| **Claimed result** | askama-rs/template-benchmark, mean render time, maud 0.27.0 vs Tera 1.20.1: big table 85.627 µs vs 1.1538 ms (13.5x), teams 125.14 ns vs 3.8678 µs (30.9x); Handlebars 6.4.1 3.5731 ms and 5.2573 µs (41.7x, 42.0x); sailfish 0.10.2 32.349 µs and 75.273 ns (ratios derived from page data). template-benchmarks-rs (rustc 1.68.0, M1 Pro): big table 72.305 µs vs Tera 857.40 µs, teams 124.53 ns vs Tera 3.0062 µs (11.9x, 24.1x, ratios derived from page data) |
| **Workload** | 'Big table' (a 100x100 HTML table of integers) and 'teams' (four teams with an if-driven class attribute and escaped strings). In the 2026 suite each engine renders into a reused buffer, but the maud implementation assigns a freshly allocated String from html! on every iteration; Tera parses once and builds its Context with serde on every render. Criterion, 500 samples, 60 s per engine. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, pinned to one core with taskset. 2023 run: MacBook Pro 16 (2021), M1 Pro. |
| **OS** | Linux (GitHub Actions runner); the 2023 run does not state its OS |
| **Toolchain** | Stable rustc at run time (version not recorded), cargo update before building, default bench profile (no LTO). 2023 run: rustc 1.68.0, cargo bench, git dependencies pinned by Cargo.lock. |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-14 |
| **Platforms** | Any Rust target; no_std with alloc |
| **Install** | cargo add maud |
| **Links** | [repository](https://github.com/lambda-fairy/maud) · [documentation](https://docs.rs/maud) · [benchmark](https://askama-rs.github.io/template-benchmark/) |

## Verdict

maud's README calls its compiled templates 'blazing fast' without numbers; an independent suite bears that out against the runtime engines, with maud 0.27.0 rendering a 100x100 table 13.5x faster than Tera and a small page 31x faster (42x for both against Handlebars), and the 2023 run showing 12x and 24x. Among compiled engines it sits mid-pack, 2.6x behind sailfish on the table.

**Why tier B:** Two benchmarks run by askama maintainers, not maud's authors, with public code; the current one records no CPU model or rustc version, and the 2023 one is old.

## Use it when

- You prefer writing HTML as Rust code, with components as ordinary functions, and want compile-time checking of every value
- You are replacing a runtime engine on a server where templates ship inside the binary

## Skip it when

- Designers or non-Rust developers edit the templates: there are no HTML template files, only Rust macro syntax
- Templates must hot-reload or come from users at run time
- Raw render speed is the deciding factor: sailfish and vy were 2.6x-3x faster on the large table in the same run

## How it is fast

The html! proc macro turns the markup into Rust at compile time: adjacent static text is merged into single push_str calls, the output String is created with a capacity estimated from the template's literal size, dynamic values are escaped straight into that String, and integers are formatted with itoa. There is no template file, parser or context map at run time.

## What it costs

- Compiled templates: every markup change is a Rust rebuild and there is no hot reload; large html! blocks add proc-macro compile time
- Macro DSL rather than HTML, so existing HTML must be translated and editor support depends on rust-analyzer's macro handling
- maud's last release is 0.27.0 from February 2025, though the repository is still active

## Problems with the evidence

- The maud benchmark code allocates a new String on each render while most other engines write into a reused buffer, which slightly penalizes maud
- The 2026 run date comes from the results site's Last-Modified header (2026-06-05); no CPU model or rustc version recorded, and dependencies were resolved with cargo update and no lockfile
- Tera 2.0 was released after the run and has no published numbers
- Two microbenchmarks only; maud's own repository publishes no benchmark
- The 2023 numbers are from rustc 1.68.0 and an earlier maud from git

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> This unique approach makes Maud templates blazing fast, super type-safe, and easy to deploy.
>
> — [github.com/lambda-fairy/maud/blob/b95c8494760c3bb640d2a973c4f69d296…](https://github.com/lambda-fairy/maud/blob/b95c8494760c3bb640d2a973c4f69d29671e11db/README.md)

> Mean 85.371 µs 85.627 µs 85.889 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/maud%…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/maud%20v0.27.0/report/index.html)

> Mean 125.01 ns 125.14 ns 125.37 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/maud%20v0…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/maud%20v0.27.0/report/index.html)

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

> Mean 32.312 µs 32.349 µs 32.424 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailf…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 75.152 ns 75.273 ns 75.445 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%20v0.10.2/report/index.html)

> *output = html! {
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/maud/src/lib.rs)

> maud = "0.27"
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/maud/Cargo.toml)

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

> These results are from 2023-3-11 (rustc 1.68.0), running on an MacBook Pro 16 (2021) M1 Pro CPU.
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Maud          time:   [71.931 µs 72.305 µs 72.697 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Tera          time:   [856.34 µs 857.40 µs 858.65 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Maud              time:   [124.09 ns 124.53 ns 125.07 ns]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Tera              time:   [3.0020 µs 3.0062 µs 3.0105 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

</details>
