# mexe (arithmetic expression evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Tiny LL(1) evaluator for + - * / expressions, said to be 4-10x faster than meval and about 2x faster than fasteval, with no published figures.

| | |
|---|---|
| **Beats** | meval 0.2, fasteval 0.2 and evalexpr 8.1 |
| **Claimed result** | about 4-10x faster than meval, about 2x faster than fasteval; evalexpr generally the slowest |
| **Workload** | Evaluating arithmetic expression strings (criterion benchmark comparing the crates) |
| **Metric** | time per evaluation |
| **Hardware** | GitHub Actions runner (unspecified) |
| **Last commit** | 2023-08-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add mexe |
| **Links** | [repository](https://github.com/yds12/mexe) · [documentation](https://docs.rs/mexe) · [benchmark](https://github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267/README.md) |

## Verdict

The README gives only rounded ratios (4-10x faster than meval, about 2x faster than fasteval) and points to GitHub Actions runs for the data; no figures, inputs or runner details are published in the repository. mexe evaluates only + - * / on plain decimals with parentheses, with no variables, functions or exponent notation, so it is not a substitute for the crates it is compared with, and it has had no commits since August 2023.

**Why tier D:** Directional ratios in the README; the measurements live in CI logs on shared runners that are not reproduced in the repository.

## Use it when

- Evaluating untrusted or user-typed four-function arithmetic where nothing else is needed

## Skip it when

- You need variables, functions, exponents or precompiled expressions: exmex or fasteval cover those
- You need a maintained crate

## How it is fast

A single-pass LL(1) recursive-descent parser over the input bytes that evaluates while parsing, with no dependencies and minimal allocation; it supports far less syntax than the crates it is compared with.

## What it costs

- No variables, functions, exponent notation or floats written without a leading or trailing digit

## Problems with the evidence

- No benchmark numbers are in the repository; the README links to CI runs
- meval and fasteval are themselves unmaintained, and the evalexpr version benchmarked (8.1) is several majors old

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> it's about 4-10x faster than `meval`, about 2x faster than `fasteval`, and the fully-featured `evalexpr` is generally the slowest.
>
> — [github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267…](https://github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267/README.md)

> Floats are represented as `X.Y` where `X` and `Y` are non-empty sequences of digits. The notation with exponents for floats or omitting either side of the point is not accepted.
>
> — [github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267…](https://github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267/README.md)

> meval = "0.2" fasteval = "0.2" evalexpr = "8.1"
>
> — [github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267…](https://github.com/yds12/mexe/blob/9fa7c0b8ecc2dce8d450887ebb5b987577d0f267/Cargo.toml)

</details>
