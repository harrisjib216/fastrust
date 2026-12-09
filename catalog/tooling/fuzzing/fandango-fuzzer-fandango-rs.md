# FANDANGO-RS (constrained grammar-based input generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Fuzzing](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `EUPL-1.2` · 🟢 active

> Rust reimplementation of the FANDANGO constrained input generator, reported 3-4 orders of magnitude faster than the Python original.

| | |
|---|---|
| **Beats** | FANDANGO, the Python evolutionary language-based testing tool (grammar plus constraints), and earlier constraint-solving generators such as ISLa |
| **Claimed result** | Improves performance by 3-4 orders of magnitude over the current state of the art, reducing hours of generation and constraint solving to seconds; 401 valid C test inputs per minute in the compiler case study |
| **Workload** | Generating inputs that satisfy grammar plus semantic constraints for CSV, reStructuredText, a scriptsize C subset and XML (FANDANGO's evaluation subjects), each tool pinned to one core |
| **Metric** | Generation time |
| **Toolchain** | Nightly Rust (RUSTFLAGS=-Znext-solver), cargo bench profile |
| **Measured** | 2026-07 |
| **Last commit** | 2026-07-31 |
| **Platforms** | Rust library and generator; includes a bare-metal firmware demo |
| **Install** | git clone https://github.com/fandango-fuzzer/fandango-rs and build with cargo |
| **Links** | [repository](https://github.com/fandango-fuzzer/fandango-rs) · [documentation](https://arxiv.org/abs/2511.05987) · [benchmark](https://arxiv.org/abs/2511.05987v3) |

## Verdict

The paper reports 3-4 orders of magnitude over the state of the art, turning hours of generation into seconds, and its artifact times the Python FANDANGO evaluation scripts against the Rust models benchmark on one pinned core. But the abstract credits the gain to two things at once, compiling grammars into Rust types and using better evolutionary algorithms, and the runtime implements an approximate version of the original FANDANGO algorithm, so the figure is not a like-for-like language comparison. Only the range is quotable; the per-subject tables are in the PDF.

**Why tier D:** First-party; the artifact and benchmark script are public, but the only quotable numbers are the abstract's order-of-magnitude range, with no hardware or toolchain on a readable page.

## Use it when

- Generating many structured test inputs under semantic constraints, such as compiler or parser testing
- Constraint sets the Python FANDANGO cannot solve in reasonable time

## Skip it when

- You need FANDANGO's Python constraint language and ecosystem unchanged
- Coverage-guided mutation fuzzing of a binary, which cargo-fuzz or LibAFL already cover

## How it is fast

Grammar definitions are turned into Rust types and trait implementations at build time, so parsing, mutation and constraint evaluation are compiled and optimized per grammar rather than interpreted over a generic tree in Python, and the search uses stronger evolutionary algorithms (NSGA-II among them).

## What it costs

- Grammars are compiled into Rust code, adding a build step per grammar
- The benchmark script builds with the nightly-only -Znext-solver flag

## Problems with the evidence

- The speedup mixes language and algorithm changes, as the abstract says
- The Rust runtime implements an approximate version of the original FANDANGO algorithm
- Only the abstract range is quotable; per-subject numbers are in the PDF
- Research artifact tied to a paper submission

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> we present a novel approach for evolutionary language-based testing that improves performance by 3-4 orders of magnitude over the current state of the art, reducing hours of generation and constraint solving time to seconds.
>
> — [arxiv.org/abs/2511.05987v3](https://arxiv.org/abs/2511.05987v3)

> (1) carefully transforming grammar definitions into Rust types and trait implementations, ensuring that the compiler may near-maximally optimize arbitrary operations on arbitrary grammars; and (2) using better evolutionary algorithms
>
> — [arxiv.org/abs/2511.05987v3](https://arxiv.org/abs/2511.05987v3)

> FANDANGO-RS is able to generate 401 diverse, complex, and valid test inputs for a C compiler per minute.
>
> — [arxiv.org/abs/2511.05987v3](https://arxiv.org/abs/2511.05987v3)

> This contains the implementations of (an approximate version of) the original FANDANGO algorithm and NSGA-II.
>
> — [github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c75812051…](https://github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c758120518facc33f6ced8811b/README.md)

> export RUSTFLAGS="-Znext-solver"
>
> — [github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c75812051…](https://github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c758120518facc33f6ced8811b/baselines/profile.sh)

> taskset -c 0 cargo bench -p baselines --profile bench --bench models -- default
>
> — [github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c75812051…](https://github.com/fandango-fuzzer/fandango-rs/blob/23106e05f7a010c758120518facc33f6ced8811b/baselines/profile.sh)

</details>
