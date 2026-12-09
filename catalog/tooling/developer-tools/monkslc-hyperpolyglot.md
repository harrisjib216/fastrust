# hyperpolyglot (programming-language detector based on Linguist)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust port of Linguist's language detection that its 2020 README times at 9-10x faster than enry and 17-24x faster than Linguist single-threaded.

| | |
|---|---|
| **Beats** | GitHub Linguist (Ruby) and its Go port enry |
| **Claimed result** | samples dir mean: hyperpolyglot 1,188 ms (multi-threaded) / 2,424 ms (single) vs enry 21,619 ms and Linguist 42,407 ms; Rust repo: 3,808 / 8,341 ms vs enry 82,300 ms and Linguist 196,780 ms; Linux kernel: 7.5833 s single-threaded vs enry 137.6046 s |
| **Workload** | Detect the language makeup of a directory tree: Linguist's samples directory, the rust-lang/rust repository and the Linux kernel |
| **Metric** | Wall-clock time (hyperfine mean) |
| **Hardware** | 8gb 3.1 GHz Dual-Core Intel Core i5 MacBook Pro |
| **OS** | macOS (implied) |
| **Measured** | 2020-04 |
| **Last commit** | 2023-05-17 |
| **Platforms** | Any Rust target |
| **Install** | cargo install hyperpolyglot |
| **Links** | [repository](https://github.com/monkslc/hyperpolyglot) · [documentation](https://docs.rs/hyperpolyglot) · [benchmark](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md) |

## Verdict

hyperfine runs from April 2020 have the single-threaded detector 8.9x faster than enry and 17.5x faster than Linguist on the samples directory, and 9.9x and 23.6x on the Rust repository. Multithreading roughly halves that again. The README itself says the Linux-kernel result (18x over enry single-threaded) comes from an extra .h heuristic the others lack, so part of the gap is a different algorithm, and detection accuracy against Linguist is not measured. The language data and heuristics are frozen at 2020 Linguist, the last release was July 2020, and the enry and Linguist versions are not stated.

**Why tier C:** First-party hyperfine runs with the machine named; tool versions and toolchain not stated.

## Use it when

- You need Linguist-style language breakdowns of large trees from a Rust program or CI job

## Skip it when

- You need current Linguist language definitions (hyperpolyglot's data is from 2020)
- You need results that match GitHub's own language bar exactly

## How it is fast

Compiled filename/extension/shebang lookups and Linguist's heuristics as precompiled regexes, a naive Bayes classifier only as the fallback, and parallel directory traversal; no Ruby interpreter startup or per-file object overhead.

## What it costs

- Uses file counts rather than byte counts for directory makeup, unlike Linguist

## Problems with the evidence

- The Linux-kernel gap is partly an extra .h heuristic the other tools do not have
- Accuracy versus Linguist is described, not measured
- enry and Linguist versions not given; single 2020 laptop run

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> * Benchmarks were run on a 8gb 3.1 GHz Dual-Core Intel Core i5 MacBook Pro
>
> — [github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50…](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md)

> |hyperpolyglot (multi-threaded) |1,188    |1,186      |1,166   |1,226   | |hyperpolyglot (single-threaded)|2,424    |2,424      |2,414   |2,442   | |enry                           |21,619   |21,566     |21,514  |21,855  | |Linguist                       |42,407   |42,386     |42,070  |42,856  |
>
> — [github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50…](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md)

> |hyperpolyglot (multi-threaded) |3,808    |3,751      |3,708   |4,253   | |hyperpolyglot (single-threaded)|8,341    |8,334      |8,276   |8,437   | |enry                           |82,300   |82,215     |82,021  |82,817  | |Linguist                       |196,780  |197,300    |194,033 |202,930 |
>
> — [github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50…](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md)

> |hyperpolyglot (single-threaded)|7.5833   |7.5683   |7.5445  |7.6489  | |enry                           |137.6046 |137.4229 |137.1955|138.8694|
>
> — [github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50…](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md)

> The reason hyperpolyglot is so much faster here is the heuristic added to .h files which significantly speeds up detection for .h files that can't be classified with the Objective-C or C++ heuristics
>
> — [github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50…](https://github.com/monkslc/hyperpolyglot/blob/a55a3b58eaed09b4314ef93d78e50a80cfec36f4/README.md)

</details>
