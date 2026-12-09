# fasteval (algebraic expression evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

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

**Why tier C:** First-party; CPU, OS and method stated and the raw ns/iter results are committed, but the competitor harnesses are not in the repository and the rustc version is not given.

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

- Measured in December 2019 on a 2012 laptop; no newer comparison, and evalexpr is absent
- fasteval rows time 1,000 evaluations per iteration while competitor rows time one, so per-call figures above divide fasteval's by 1,000
- Results are the minimum over many runs, not a median
- First-party; competitor benchmark code is not in the repository

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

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

</details>
