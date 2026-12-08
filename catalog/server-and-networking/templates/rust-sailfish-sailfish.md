# sailfish (compiled EJS-style templates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Compiled EJS-style template engine; renders 36x (big table) to 51x (small page) faster than Tera in an independent 17-engine suite, fastest or second fastest of them all.

| | |
|---|---|
| **Beats** | Tera 1.20.1 and Handlebars 6.4.1, the runtime-parsed engines, in askama-rs/template-benchmark's June 2026 run; Tera and Handlebars from git in template-benchmarks-rs's March 2023 run, the benchmark sailfish's README links. Tera 2, released 2026-06-26, has not been measured. |
| **Claimed result** | askama-rs/template-benchmark, mean render time, sailfish 0.10.2 vs Tera 1.20.1: big table 32.349 µs vs 1.1538 ms (35.7x), teams 75.273 ns vs 3.8678 µs (51.4x); Handlebars 6.4.1 took 3.5731 ms and 5.2573 µs (110x, 70x); vy took 28.489 µs on the big table (ratios derived from page data). template-benchmarks-rs (rustc 1.68.0, M1 Pro): big table 17.711 µs vs Tera 857.40 µs and Handlebars 3.6656 ms; teams 90.015 ns vs Tera 3.0062 µs and Handlebars 3.4808 µs (48x and 33x vs Tera, ratios derived from page data) |
| **Workload** | Two templates rendered into a reused output buffer: 'big table', a 100x100 HTML table of integers (no escaping needed, many loop iterations), and 'teams', a small page listing four teams with an if condition and escaped strings. Criterion, 500 samples, 60 s measurement per engine. Tera and Handlebars templates are parsed once up front; each render builds their context from the input struct with serde. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (x86-64), CPU model not stated, benchmark pinned to one core with taskset. 2023 run: MacBook Pro 16 (2021), M1 Pro. |
| **OS** | Linux (GitHub Actions runner); the 2023 run does not state its OS |
| **Toolchain** | Stable rustc at run time (version not recorded), cargo update before building, cargo bench with the default bench profile (no LTO). 2023 run: rustc 1.68.0, cargo bench, dependencies from git pinned by Cargo.lock. |
| **Measured** | 2026-06 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Any Rust target; SSE2 and AVX2 HTML escaping on x86_64 with a scalar fallback elsewhere |
| **Install** | cargo add sailfish |
| **Links** | [repository](https://github.com/rust-sailfish/sailfish) · [documentation](https://docs.rs/sailfish) · [benchmark](https://askama-rs.github.io/template-benchmark/) |

## Verdict

sailfish's README only says 'extremely fast' and points at template-benchmarks-rs, but the claim holds in the current independent suite: sailfish 0.10.2 rendered the 100x100 table 36x faster than Tera and the teams page 51x faster, the fastest of 17 engines on teams and second to vy on the table. The 2023 run it links shows the same order of gap (48x and 33x). Most of that gap is compiled vs runtime-parsed templates, not sailfish alone: askama, markup and maud are 13x to 35x faster than Tera in the same run.

**Why tier B:** askama-rs/template-benchmark is maintained by an askama maintainer, not sailfish's authors, with public code and per-engine Criterion reports; no CPU model or rustc version is recorded, so it falls short of A.

## Use it when

- Server-rendered HTML is a measurable share of request time and the templates are fixed at build time
- You want template logic written as ordinary Rust (closures, matches, method calls) inside the template
- You are moving off Tera or Handlebars and can give up runtime-loaded templates

## Skip it when

- Templates must be edited or reloaded without recompiling, or are supplied by users at run time: use a runtime engine such as MiniJinja or Tera
- You need Jinja-style template inheritance (blocks and extends); sailfish lists it as a planned feature, so askama or MiniJinja fit better
- Rendering is a small part of the response time: a 3.8 µs Tera page is already cheap next to I/O

## How it is fast

Templates are translated to Rust at build time by a derive macro, so rendering is straight-line pushes of literal chunks into a buffer with no parsing, no context map and no serde conversion. The output buffer is pre-sized from a running size hint updated after each render, integers are written with itoap and floats with ryu, and HTML escaping uses SSE2/AVX2 on x86_64. Embedded code is plain Rust, so loops and conditions compile to native control flow.

## What it costs

- Compiled templates: every template change needs a rebuild, there is no hot reload, and the derive macro adds compile time
- Templates can only render the types and fields known at compile time; no rendering of arbitrary user-supplied templates
- unsafe code in the buffer and SIMD escaping paths
- EJS syntax with embedded Rust, which designers used to Jinja or Handlebars syntax will need to learn

## Problems with the evidence

- The June 2026 run measured sailfish 0.10.2 (the suite pins 0.10), not the current 0.11 line, and Tera 1.20.1; Tera 2.0 was released three weeks later and has no published numbers here
- The run date comes from the results site's Last-Modified header (2026-06-05); the repository's last commit is 2026-03-30 and the weekly scheduled rerun has not redeployed since
- Shared GitHub Actions runner with no CPU model or rustc version recorded; dependencies resolved by cargo update at run time with no lockfile
- Two microbenchmarks only; no inheritance, includes or filters are exercised
- The 2023 numbers are old (rustc 1.68.0), their sailfish benchmark was contributed by sailfish's author, and its big-table template emits no whitespace while askama's escapes every integer, so the templates were not equivalent
- The sailfish README gives no numbers of its own; its benches directory says the benchmarks were removed in favour of template-benchmarks-rs

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Extremely fast (See [benchmarks](https://github.com/djc/template-benchmarks-rs))
>
> — [github.com/rust-sailfish/sailfish/blob/efcd80adc8f668fc295b4ac0f52d…](https://github.com/rust-sailfish/sailfish/blob/efcd80adc8f668fc295b4ac0f52d59830c81a817/README.md)

> benchmark programs were removed in favour of https://github.com/djc/template-benchmarks-rs
>
> — [github.com/rust-sailfish/sailfish/blob/efcd80adc8f668fc295b4ac0f52d…](https://github.com/rust-sailfish/sailfish/blob/efcd80adc8f668fc295b4ac0f52d59830c81a817/benches/README.md)

> Mean 32.312 µs 32.349 µs 32.424 µs
>
> — [askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailf…](https://askama-rs.github.io/template-benchmark/big_table%20(compiled)/sailfish%20v0.10.2/report/index.html)

> Mean 75.152 ns 75.273 ns 75.445 ns
>
> — [askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%…](https://askama-rs.github.io/template-benchmark/teams%20(compiled)/sailfish%20v0.10.2/report/index.html)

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

> The benchmarking was done on Github's action runners, on an AMD-64 Linux system.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

> Currently, we compare 17 different template engines.
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/README.md)

> run: taskset --cpu-list "$(( $RANDOM  % ($(nproc) - 2) + 2 ))" cargo bench --bench template-benchmark -- --nocapture
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/.github/workflows/rust.yml)

> sailfish = "0.10"
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/sailfish/Cargo.toml)

> tera = { version = "1", default-features = false }
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/tera/Cargo.toml)

> let context = Context::from_serialize(input)?;
>
> — [github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49…](https://github.com/askama-rs/template-benchmark/blob/56a5b5eab3911f64f64a49feadc46c76419424b0/tmpls/tera/src/lib.rs)

> These results are from 2023-3-11 (rustc 1.68.0), running on an MacBook Pro 16 (2021) M1 Pro CPU.
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Handlebars    time:   [3.6592 ms 3.6656 ms 3.6717 ms]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Sailfish      time:   [17.695 µs 17.711 µs 17.729 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Big table/Tera          time:   [856.34 µs 857.40 µs 858.65 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Handlebars        time:   [3.4753 µs 3.4808 µs 3.4860 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Sailfish          time:   [89.921 ns 90.015 ns 90.100 ns]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

> Teams/Tera              time:   [3.0020 µs 3.0062 µs 3.0105 µs]
>
> — [github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5ae…](https://github.com/rosetta-rs/template-benchmarks-rs/blob/61ff923dd33d2f5aef358a682a09a640b828193f/README.md)

</details>
