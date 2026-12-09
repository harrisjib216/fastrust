# Rable (bash parser, Rust reimplementation of Parable)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> Rust reimplementation of the Parable bash parser with the same Python API; about 9.5x faster than the pure-Python original.

| | |
|---|---|
| **Beats** | Parable, the pure-Python bash parser it replaces API-for-API |
| **Claimed result** | Overall 2.1ms vs 221us (9.5x); simple command 41us vs 5us (8.1x); 5-stage pipeline 144us vs 14us (10.6x); nested compound 265us vs 27us (10.0x); complex real-world script 640us vs 67us (9.5x) |
| **Workload** | Parsing four bash inputs to S-expression ASTs through the Python API, 1,000 iterations each |
| **Metric** | Time per parse |
| **Last commit** | 2026-11-10 |
| **Platforms** | Python 3.12+ wheels; Rust crate |
| **Install** | pip install rable |
| **Links** | [repository](https://github.com/mpecan/rable) · [documentation](https://pypi.org/project/rable/) · [benchmark](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md) |

## Verdict

A drop-in replacement measured against the pure-Python original through the Python API on the same inputs, passing all 1,604 of Parable's tests; about 10x is typical for moving a recursive-descent parser from Python to Rust. Only four inputs are timed and no machine is stated.

**Why tier C:** First-party; the benchmark script and a just recipe are public, but no hardware or versions are given.

## Use it when

- Tools that parse many shell scripts (linters, security scanners, AI agents checking commands)

## Skip it when

- Parsing a handful of short commands, where Parable is already sub-millisecond

## How it is fast

The same lexer and recursive-descent grammar compiled to native code, producing the AST in Rust and converting it to Python objects once.

## What it costs

- Compiled wheel instead of pure Python

## Problems with the evidence

- Only four inputs timed
- No hardware or versions stated
- Where Parable and bash disagree, Rable follows bash, so outputs can differ from Parable

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Rable is approximately **9.5x faster** than Parable across all test inputs:
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> | Simple command | 41us | 5us | 8.1x |
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> | Pipeline (5 stages) | 144us | 14us | 10.6x |
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> | Nested compound | 265us | 27us | 10.0x |
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> | Complex real-world script | 640us | 67us | 9.5x |
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> | **Overall** | **2.1ms** | **221us** | **9.5x** |
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/README.md)

> iterations = 1000
>
> — [github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba675…](https://github.com/mpecan/rable/blob/a0d71920c28b15744d4e84a5ff6e51d8eba67519/tests/benchmark.py)

</details>
