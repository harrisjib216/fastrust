# exmex (math expression parser and evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Math expression parser and evaluator that evaluates parsed expressions 12x to 30x faster than evalexpr, at the cost of slower parsing.

| | |
|---|---|
| **Beats** | evalexpr 12.0.2 (the most used expression evaluator crate); earlier versions of the benchmark also compared meval and fasteval, both now unmaintained |
| **Claimed result** | Mean time of 5 evaluations, µs (evalexpr vs exmex f64): sin 3.26 vs 0.16, power 2.73 vs 0.19, nested 6.6 vs 0.56, compile 9.43 vs 0.31; exmex Val type 0.61 / 0.56 / 1.27 / 1.02. Parsing all four expressions: evalexpr 21.92 µs vs exmex 36.69 (27.40 uncompiled). Evaluation is 20x, 14x, 12x and 30x faster than evalexpr, and parsing 1.7x slower (derived from page data). |
| **Workload** | Parsing four arithmetic expressions with sin, powers and nesting in x, y, z, then evaluating each five times with increasing x |
| **Metric** | time (µs) |
| **Hardware** | MacBook Pro M1 Max |
| **OS** | macOS |
| **Toolchain** | cargo bench (criterion, sample size 10, best of several invocations) |
| **Measured** | 2025-10 |
| **Last commit** | 2026-05-23 |
| **Platforms** | Any Rust target |
| **Install** | cargo add exmex |
| **Links** | [repository](https://github.com/bertiqwerty/exmex) · [documentation](https://docs.rs/exmex) · [benchmark](https://github.com/bertiqwerty/exmex-benchmarks/blob/b34b4e73697f37f6ba487adc9ede3658b573c4f7/README.md) |

## Verdict

On the author's benchmark it evaluates parsed expressions 12x to 30x faster than evalexpr, which supports the evaluation-speed claim; the author also states, and the table shows, that parsing is slower (36.69 vs 21.92 µs for all four expressions). The evalexpr side sets three variables in a string-keyed HashMapContext before every evaluation, which is evalexpr's normal API but adds work exmex does not do.

**Why tier C:** First-party criterion benchmark in a separate public repository with the run command and machine (MacBook Pro M1 Max) stated, but no rustc version, and it reports the best of several invocations rather than a distribution.

## Use it when

- You parse an expression once and evaluate it many times (plotting, fitting, user-defined formulas)
- You need partial derivatives of user-provided expressions

## Skip it when

- Expressions are parsed once and evaluated once: parsing is the slower part
- You need a small scripting language with statements, strings and assignment: evalexpr or rhai

## How it is fast

Expressions are parsed into a flat array of nodes and operators with precedence resolved up front, constant subexpressions are folded at parse time (the compiled mode), and evaluation takes variables as a slice of f64 in a fixed order instead of looking them up by name in a map.

## What it costs

- Slower parsing than evalexpr
- Variables are positional, sorted by name, rather than set in a context

## Problems with the evidence

- First-party; reports the minimum of several runs on one machine
- evalexpr evaluation includes setting three variables in a HashMapContext with String keys per call
- The parsing table's evalexpr link points to version 6.3.0 docs while the evaluation table names 12.0.2
- fasteval and meval are only compared in older README versions
- An independent October 2026 run in the README of the competing nanoexpr crate (Apple M2 Pro, rustc 1.99.0, best of six runs) did not include evalexpr in its compiled-evaluation table: there exmex 0.21.0 took 10, 10 and 37 ns on three expressions against 4, 4 and 49 ns for fasteval 0.2.4, so it was not the fastest on two of three; when each call parses again, exmex took 3440 to 6900 ns, slower than evalexpr 13.1.0's 2030 to 3050 ns, consistent with its slow parsing.

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-10</summary>

> Exmex is the fastest library for evaluating mathematical expressions I am aware of. The parsing speed on the other hand is slower than the one of many other libraries. Benchmarks can be found in [Exmex Benchmarks](https://github.com/bertiqwerty/exmex-benchmarks).
>
> — [github.com/bertiqwerty/exmex/blob/3ef98341d5e7cd484c0c862498f8c19f3…](https://github.com/bertiqwerty/exmex/blob/3ef98341d5e7cd484c0c862498f8c19f384dba8e/README.md)

> The following table shows mean runtimes of 5-evaluation-runs with increasing `x`-values on a Macbook Pro M1 Max in micro-seconds, i.e., smaller means better. [Criterion](https://docs.rs/criterion/latest/criterion/index.html)-based benchmarks can be executed via ``` cargo bench --all-features --bench benchmark -- --noplot --sample-size 10 --nresamples 10 ``` to compute the results. Reported is the …
>
> — [github.com/bertiqwerty/exmex-benchmarks/blob/b34b4e73697f37f6ba487a…](https://github.com/bertiqwerty/exmex-benchmarks/blob/b34b4e73697f37f6ba487adc9ede3658b573c4f7/README.md)

> Median time per evaluation:
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | Crate | Arithmetic | Functions | Variables |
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
