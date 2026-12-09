# fzero (grammar-based fuzz input generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Fuzzing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Compiles a JSON grammar into a standalone Rust input generator; against the F1 fuzzer it was 1.14x to 5.05x faster on an HTML grammar but tied or up to 16% slower on a JSON grammar.

| | |
|---|---|
| **Beats** | The F1 grammar fuzzer from Gopinath and Zeller's paper "Building Fast Fuzzers" (vrthra/F1), generating from the same html.json and json.json grammars |
| **Claimed result** | Generation throughput in MiB/s, fzero vs F1: html.json depth=4 5330 vs 1295 (4.11x), depth=8 1760 vs 348 (5.05x), depth=16 338 vs 195 (1.73x), depth=32 218 vs 175 (1.25x), depth=64 201 vs 175 (1.14x); json.json depth=4 97 vs 97 (1.00x), depth=8 79 vs 93 (0.84x), depth=16 83 vs 89 (0.93x), depth=32 85 vs 88 (0.97x), depth=64 85 vs 90 (0.94x). Code generation for html.json: under 10 seconds vs over 25 minutes for F1. |
| **Workload** | Generating random inputs from the html.json and json.json grammars shipped with F1, with maximum expansion depth 4, 8, 16, 32 and 64, measured as output bytes per second by the generated benchmarking program |
| **Metric** | throughput (MiB/s, single core) |
| **Hardware** | Intel Core i7-8700 @ 3.20GHz (turbo 4.3 GHz), single core |
| **Toolchain** | Generated program built with rustc -O -g -C target-cpu=native (rustc version not stated); F1 build flags not stated |
| **Measured** | 2019-11-22 |
| **Last commit** | 2020-08-12 |
| **Platforms** | Any target rustc supports; the generated fuzzer is plain Rust with no assembly |
| **Install** | git clone https://github.com/gamozolabs/fzero_fuzzer && cargo run --release <grammar.json> <out.rs> <out binary> <max depth> (not published on crates.io) |
| **Links** | [repository](https://github.com/gamozolabs/fzero_fuzzer) · [benchmark](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md) |

## Verdict

The author's own table supports a win only on the HTML grammar (1.14x to 5.05x, largest at shallow depths 4 and 8); on the JSON grammar fzero tied F1 at depth 4 and was 3% to 16% slower at depths 8 to 64. The README prose that it beats F1 by 30-50% in most situations and is slower only in rare cases does not match its own table, which shows it slower on 4 of the 10 rows. The much faster code generation (under 10 seconds vs over 25 minutes for html.json) is stated but not measured in detail.

**Why tier C:** First-party README table with the CPU stated and the generator code public (it compiles the generated fuzzer with rustc -O -g -C target-cpu=native), but no rustc version, no F1 build flags, no run count and no published harness for the F1 side.

## Use it when

- You need very fast generation from a context-free grammar written in F1's JSON format and can pipe the output into your target yourself
- Your grammar resembles html.json, with many short terminals at shallow depth, where the measured win was largest

## Skip it when

- You want a maintained, coverage-guided fuzzer (cargo-fuzz, AFL++, LibAFL); fzero only generates inputs and its own README says getting them out needs some quick hacks
- Your grammar resembles json.json, where it was no faster than F1

## How it is fast

Each grammar rule becomes its own Rust function (a match on a xorshift random number for alternatives, straight-line calls for sequences), so rustc can inline and optimize the whole grammar; terminals are appended with an unsafe ptr::copy_nonoverlapping into the output Vec, which the author found faster than extend_from_slice, and all state lives in one struct rather than globals.

## What it costs

- Generates and compiles a new Rust program per grammar and depth, so every change needs a rustc run
- Uses unsafe pointer copies in generated code unless SAFE_ONLY is set

## Problems with the evidence

- fzero simply returns when the depth limit is hit, while F1 resolves to the nearest terminal tokens; the README admits this difference, so the two tools do not produce the same inputs and MiB/s is not like-for-like
- The README prose (30-50% faster in most situations, slower in rare cases) is more favourable than its own table, where 4 of 10 rows are slower
- Single-core numbers from one machine; rustc version, F1 build flags and run counts are not given
- The default build uses unsafe code for appending terminals; setting SAFE_ONLY switches to extend_from_slice, which the author says was over 4x slower in some scenarios, and no numbers are published for the safe mode
- Measured in November 2019 against the F1 release of that time; neither tool has been updated since

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> All tests on a single core of a `Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz` with a turbo clock rate of 4.3 GHz  All numbers in `MiB/second`.
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> | html.json depth=4  |         5330 |      1295 |   4.11x | | html.json depth=8  |         1760 |       348 |   5.05x | | html.json depth=16 |          338 |       195 |   1.73x | | html.json depth=32 |          218 |       175 |   1.25x | | html.json depth=64 |          201 |       175 |   1.14x | | json.json depth=4  |           97 |        97 |   1.00x | | json.json depth=8  |           79 |   …
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> the F1 fuzzer took over 25 minutes to produce the code. This fuzzer is capable of producing a Rust application in under 10 seconds.
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> This project is on some performance metrics about 20-30% slower than the F1 fuzzer, but these scenarios are rare. However, in most situations we've been about to out-perform F1 by about 30-50%, and in extreme cases (html.json depth=8) we've observed over a 4x speedup.
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> The F1 fuzzer mentions a technique that will resolve to the nearest terminal tokens when stack depth is exceeded. We haven't implemented this technique
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> This project uses a small amount of `unsafe` code to provide the same semantics of `extend_from_slice` but in a much faster way (over 4x faster).
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/README.md)

> // rustc -O -g test.rs -C target-cpu=native
>
> — [github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2…](https://github.com/gamozolabs/fzero_fuzzer/blob/712a566d7acf7db6266417de2b2f9a06b5ca94e1/src/main.rs)

</details>
