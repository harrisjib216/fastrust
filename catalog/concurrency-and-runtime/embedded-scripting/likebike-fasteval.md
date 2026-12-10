# fasteval (algebraic expression evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Expression evaluator 3x to 13x faster than meval and caldyn to parse and evaluate in 2019 tests; unmaintained since 2020, and evalexpr was never compared.

| | |
|---|---|
| **Beats** | meval 0.2 (the most used expression evaluator in 2019), caldyn, rsc, calc, tinyexpr (Rust and C), bc and python3; evalexpr, the most used one today, is not in the comparison |
| **Claimed result** | Docs: fasteval "achieves the fastest times across every benchmark and in every mode of operation"; for x * 2, "4.4x as fast as the closest competitor (caldyn)" compiled and "3.3x as fast" interpreted; compiled sin(x) with unsafe variables "8% slower" than tinyexpr C. Raw results for "x * 2": fasteval parse_eval_1000x 179107 ns/iter, preparse_precompile_eval_1000x 17636 ns/iter; meval parse_eval 2,289 ns/iter, preparse_eval 1,484 ns/iter; caldyn ez 607 ns/iter, preparse_precompile_eval_1000x 77,540 ns/iter. Per evaluation that is 179 ns against 2,289 ns for meval (12.8x) and 17.6 ns compiled against 1,484 ns pre-parsed meval (84x) (derived from page data). |
| **Workload** | Parse and evaluate, evaluate a pre-parsed expression, or evaluate a compiled expression, for six expressions (3 * 3 - 3 / 3, 2 ^ 3 ^ 4, x * 2, sin(x), the quadratic formula and a long constant expression); fasteval rows time 1,000 evaluations per iteration, competitor rows one call; libtest bench, fastest of repeated runs. |
| **Metric** | time (ns/iter, libtest bench) |
| **Hardware** | Intel Core i7-3610QM @ 2.3 GHz (Asus G55V, 2012 laptop), performance governor |
| **OS** | Ubuntu 18.04 |
| **Toolchain** | cargo bench with RUSTFLAGS="--emit=asm", random code-shift padding between runs; rustc version not stated |
| **Measured** | 2019-12 |
| **Last commit** | 2020-09-21 |
| **Platforms** | Any Rust target (unsafe-vars and nightly features optional) |
| **Install** | cargo add fasteval |
| **Links** | [repository](https://github.com/likebike/fasteval) · [documentation](https://docs.rs/fasteval) · [benchmark](https://docs.rs/fasteval/0.2.4/fasteval/) |

## Verdict

The 2019 numbers, kept in the benchmark template, support the claim against the crates of the time: for "x * 2" fasteval parses and evaluates in 179 ns against 2,289 ns for meval (12.8x) and 607 ns for caldyn (3.4x), and a compiled expression evaluates in 17.6 ns against 77.5 ns for caldyn (4.4x, as the docs say) and 1,484 ns for meval's pre-parsed expression. The only loss in the docs is compiled sin(x) with unsafe variables, 8% behind tinyexpr C. The numbers are seven years old, and both fasteval and meval have been unmaintained since.

**Why tier B:** The original numbers are first-party (CPU, OS and method stated, raw results committed, competitor harnesses not published, no rustc version), but two competing crates' authors have since measured fasteval independently: nanoexpr's 2026 README (M2 Pro, rustc 1.99.0) puts it ahead of meval, evalexpr and exmex on parse-and-evaluate, while exmex's 2023 harness, which allocates String keys before each fasteval evaluation, had meval ahead.

## Use it when

- You evaluate user-supplied formulas many times with different variable values (compile once, evaluate in tens of ns)
- You need a small f64 calculator language rather than a scripting language

## Skip it when

- You need a maintained crate: the repository has had no commits since September 2020
- You need typed values, strings, assignments or booleans as first-class values, which evalexpr or a scripting engine (Rhai) provide

## How it is fast

Parsing writes into a pre-allocated Slab instead of allocating nodes, and the parser avoids redundant passes. compile() folds constants and simplifies the tree into an Instruction enum, and the eval_compiled! macro inlines the top-level match so a constant or simple expression costs no function call. Unsafe variables read f64s through raw pointers instead of a callback lookup.

## What it costs

- Values are f64 only; power is right-associative, which differs from tinyexpr and rsc
- The fastest mode (unsafe-vars) uses raw pointers to caller variables

## Problems with the evidence

- Measured in December 2019 on a 2012 laptop, without evalexpr; the newer comparisons found are third-party runs by the exmex (2023) and nanoexpr (2026) authors
- fasteval rows time 1,000 evaluations per iteration while competitor rows time one, so per-call figures above divide fasteval's by 1,000
- Results are the minimum over many runs, not a median
- First-party; competitor benchmark code is not in the repository
- Independently, the author of the competing exmex crate benchmarked fasteval 0.2.4 in April 2023 (exmex 0.17.2 README; MacBook Pro M1 Max, criterion, best of several invocations, each figure five evaluations): fasteval took 0.68, 0.78, 1.19 and 1.03 µs on four expressions against 0.42, 0.43, 0.79 and 0.99 µs for meval 0.2.0 and 3.9 to 11.06 µs for evalexpr 6.3.0, and parsed fastest (13.04 µs vs 15.00 µs for meval); that harness inserts three freshly allocated String keys into fasteval's BTreeMap context before every evaluation while meval gets a bound closure, so the evaluation gap partly reflects the harness.
- A second independent run, in the October 2026 README of the competing nanoexpr crate (Apple M2 Pro, rustc 1.99.0, best of six runs on a busy machine), supports the claim among the older crates: parsing and evaluating three expressions per call, fasteval 0.2.4 took 420, 650 and 340 ns against 1340, 1330 and 700 ns for meval 0.2.0, 2220 to 3050 ns for evalexpr 13.1.0 and 3420 to 6900 ns for exmex 0.21.0, and compiled expressions evaluated in 4, 4 and 49 ns against exmex's 10, 10 and 37 ns; only nanoexpr itself was faster on the parse-every-call table.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-10</summary>

> These benchmarks were performed on 2019-12-25.
>
> — [docs.rs/fasteval/0.2.4/fasteval/](https://docs.rs/fasteval/0.2.4/fasteval/)

> achieves the fastest times across every benchmark and in every mode of operation (interpreted, compiled, and unsafe).
>
> — [docs.rs/fasteval/0.2.4/fasteval/](https://docs.rs/fasteval/0.2.4/fasteval/)

> * For safe compiled evaluation, `fasteval` is 4.4x as fast as the closest             competitor (caldyn).           * For safe interpretation, `fasteval` is 3.3x as fast as the closest             competitor (caldyn).
>
> — [docs.rs/fasteval/0.2.4/fasteval/](https://docs.rs/fasteval/0.2.4/fasteval/)

> `fasteval` is 8% slower for compiled expressions (tinyexpr uses a              faster `sin` implementation)
>
> — [docs.rs/fasteval/0.2.4/fasteval/](https://docs.rs/fasteval/0.2.4/fasteval/)

> I am running Ubuntu 18.04 on an Asus G55V (a 2012 laptop with Intel Core i7-3610QM CPU @ 2.3GHz - 3.3GHz).
>
> — [docs.rs/fasteval/0.2.4/fasteval/](https://docs.rs/fasteval/0.2.4/fasteval/)

> // ---- Results (2019-12-04 on a 2012 laptop with Intel(R) Core(TM) i7-3610QM CPU @ 2.30GHz) ----
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> //     parse_eval_1000x                            179107 ns/iter    10798s ago
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> //     preparse_precompile_eval_1000x               17636 ns/iter     3662s ago
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> //     "x * 2" //     test parse_eval    ... bench:       2,289 ns/iter (+/- 344) //     test preparse_eval ... bench:       1,484 ns/iter (+/- 80)
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> //     "x * 2", Callback Context //     test ez                             ... bench:         607 ns/iter (+/- 61) //     test preparse_precompile_eval_1000x ... bench:      77,540 ns/iter (+/- 12,490)
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> //     for F in /sys/devices/system/cpu/cpufreq/policy*/scaling_governor; do echo performance >$F; done
>
> — [github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a569…](https://github.com/likebike/fasteval/blob/1e5154b4dca3d24575cf853ecfe36a5699e496fe/benches/bench.rs.tmpl)

> The following table shows mean runtimes of 5-evaluation-runs with increasing `x`-values on a Macbook Pro M1 Max in micro-seconds, i.e., smaller means better.
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> | [Evalexpr](https://docs.rs/evalexpr/6.3.0/evalexpr/) | 3.9      | 3.23     | 7.84    | 11.06   | more than mathematical expressions             |
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> | [Fasteval](https://docs.rs/fasteval/0.2.4/fasteval/) | 0.68     | 0.78     | 1.19    | 1.03    | only `f64`, supports a faster, unsafe mode     |
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> | [Meval](https://docs.rs/meval/0.2.0/meval/)          | 0.42     | 0.43     | 0.79    | 0.99    | only `f64`, no custom operators                |
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> | [Fasteval](https://docs.rs/fasteval/0.2.4/fasteval/) | **13.04**       |
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> | [Meval](https://docs.rs/meval/0.2.0/meval/)          | 15.00           |
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/README.md)

> context.insert("x".to_string(), x);
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/benches/benchmark.rs)

> .map(|expr| move |x: f64| expr(x, BENCH_Y, BENCH_Z))
>
> — [github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d4998446…](https://github.com/bertiqwerty/exmex/blob/40081ec955f8666ecfb92b533d499844623f5e1f/benches/benchmark.rs)

> Median time per evaluation:
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | Crate | Arithmetic | Functions | Variables |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | meval 0.2.0 | 1340 ns | 1330 ns | 700 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | evalexpr 13.1.0 | 2220 ns | 3050 ns | 2030 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | fasteval 0.2.4 | 420 ns | 650 ns | 340 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | exmex 0.21.0 | 3440 ns | 3420 ns | 6900 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> Compiled once, then evaluated with new values of `x` and `y` at each call, by `nanoexpr::compile`, `fasteval`'s `Parser` and `compile`, and `exmex::parse`:
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | fasteval 0.2.4 | 4 ns | 4 ns | 49 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | exmex 0.21.0 | 10 ns | 10 ns | 37 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> Measured on an Apple M2 Pro with rustc 1.99.0, in October 2026, as the best of six runs of the benchmark, while other work kept the machine busy.
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

</details>
