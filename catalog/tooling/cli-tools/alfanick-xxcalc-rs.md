# xxcalc (polynomial calculator, against bc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Floating-point polynomial calculator whose README calls it at least 2.5x faster than bc, with the benchmarks still 'coming soon'.

| | |
|---|---|
| **Beats** | bc, the Unix calculator (GNU Octave also named) |
| **Claimed result** | At least 2.5 times faster than bc and 'incomparable quicker' than GNU Octave (no measurements published). |
| **Workload** | Evaluating arithmetic and polynomial expressions at a command-line prompt |
| **Metric** | evaluation time |
| **Measured** | 2016-12 |
| **Last commit** | 2016-12-22 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo install xxcalc |
| **Links** | [repository](https://github.com/alfanick/xxcalc-rs) · [documentation](https://docs.rs/xxcalc) · [benchmark](https://github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291adad4ba5/README.md) |

## Verdict

The README claims xxcalc is 'at least 2.5 times faster than bc' under a Benchmarks heading that says 'Coming soon'; no benchmark was ever published, and xxcalc evaluates with floating point while bc does arbitrary-precision arithmetic, so the two do different work.

**Why tier D:** An unsupported first-party sentence; built-in cargo benchmarks exist but no results or comparison runs are published.

## Use it when

- You want an embeddable expression and polynomial evaluator in a Rust program

## Skip it when

- You need bc's arbitrary precision or scripting language

## How it is fast

A hand-written tokenizer and shunting-yard conversion to reverse Polish notation evaluated with f64 arithmetic, instead of bc's arbitrary-precision interpreter.

## What it costs

- Built-in operations are addition, subtraction, multiplication, division and exponentiation, with simple polynomial equations, far less than bc's language

## Problems with the evidence

- No benchmark behind the 2.5x claim
- Floating-point vs arbitrary-precision arithmetic is not a like-for-like comparison

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Coming soon. It is at least 2.5 times faster than `bc` and incomparable quicker than
>
> — [github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291…](https://github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291adad4ba5/README.md)

> `xxcalc` can be used to replace common `bc` Unix-utility.
>
> — [github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291…](https://github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291adad4ba5/README.md)

> Internally it uses hand-made tokenizer and a Dijskatra's shunting-yard algorithm to convert infix form into Reverse Polish Notation, which is later evaluated.
>
> — [github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291…](https://github.com/alfanick/xxcalc-rs/blob/3cc7df7dc2348a75252b37878076c291adad4ba5/README.md)

</details>
