# crunch_eval (compiled arithmetic expression evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Expression compiler for numeric formulas with variables, about 7x faster than evalexpr 8.1 at evaluating a small formula with a function call.

| | |
|---|---|
| **Beats** | evalexpr 8.1.0 (the most used expression-evaluator crate) |
| **Claimed result** | Evaluate double(x + 1): crunch_eval 48.46 ns vs evalexpr 341.83 ns; compile long expression 13.56 µs vs 32.36 µs; evaluate long constant expression 2.97 ns vs 5.96 ns |
| **Workload** | Compiling and evaluating a long constant arithmetic expression, and evaluating a short expression with one variable and one user function |
| **Metric** | time per operation (criterion) |
| **Toolchain** | criterion 0.4 |
| **Measured** | 2023-03-03 |
| **Last commit** | 2023-03-03 |
| **Platforms** | Any Rust target |
| **Install** | cargo add crunch_eval |
| **Links** | [repository](https://github.com/Redempt/crunch_eval) · [documentation](https://docs.rs/crunch_eval) · [benchmark](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md) |

## Verdict

The meaningful row, an expression with a variable and a custom function, shows 48.46 ns vs 341.83 ns, about 7x (derived from page data); but the 'compile' row times evalexpr parsing and evaluating against crunch_eval only parsing, the constant-expression row is 2.97 vs 5.96 ns, too fast to be evaluating ~60 operators, and evalexpr 8.1 is several major versions old.

**Why tier C:** First-party; the criterion bench is in the repository, but no hardware or toolchain is stated.

## Use it when

- Evaluating the same numeric formula many times with different variable values

## Skip it when

- You need strings, booleans or assignments, which evalexpr supports
- You want a maintained crate: no commits since March 2023

## How it is fast

Expressions compile once into a typed tree over a fixed-size variable array (const generic N) with plain numeric values, optionally constant-folded with flatten(), instead of evalexpr's dynamically typed Value nodes and name-based context lookups.

## What it costs

- Numeric only, with variables fixed at compile time

## Problems with the evidence

- Compile row is not like for like: evalexpr::eval parses and evaluates, crunch_eval only compiles
- The 2.97 ns and 5.96 ns rows cannot reflect a full walk of a ~60-operator tree; crunch_eval's bench also has a constant-folding variant and the README does not say which was reported
- Measured against evalexpr 8.1.0 in early 2023; no hardware stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | crunch_eval | 13.56        |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> | evalexpr    | 32.36        |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> | crunch_eval | 2.97         |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> | evalexpr    | 5.96         |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> Time to evaluate expression with variable and function:
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> | crunch_eval | 48.46        |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> | evalexpr    | 341.83       |
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/README.md)

> evalexpr = "8.1.0"
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/Cargo.toml)

> c.bench_function("compile long expression evalexpr", |b| b.iter(|| evalexpr::eval(
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/benches/bench.rs)

> c.bench_function("evaluate long expression crunch_eval flatten", |b| {
>
> — [github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6d…](https://github.com/Redempt/crunch_eval/blob/16fd11837205c842fc94e3112eedc6db124e7659/benches/bench.rs)

</details>
