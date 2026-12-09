# datalogic-rs (JSONLogic rule engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Authorization policy engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A JSONLogic engine that compiles rules to opcodes and runs them in an arena; 28x faster than jsonlogic-rs and 84x faster than json-logic-js in its benchmark.

| | |
|---|---|
| **Beats** | json-logic-js, the reference JSONLogic implementation, and jsonlogic-rs 0.5 (bestowinc), the other Rust engine; json-logic-engine (JS, interpreted and compiled) also measured |
| **Claimed result** | Geomean per evaluation over 51 suites: 10.3 ns for datalogic-rs vs 264.2 ns for jsonlogic-rs and 465.1 ns for json-logic-js. Pairwise on shared suites: jsonlogic-rs 28.1x slower over 45 suites, json-logic-js 83.6x slower over 24, json-logic-engine compiled 7.0x slower over 37. Data-dependent rules take 10-120 ns. |
| **Workload** | The JSONLogic conformance and extension test suites (51 timed suites of small payloads, hundreds of bytes), each rule pre-compiled or pre-parsed where the library allows and evaluated repeatedly against its data; median of 3 samples of about 200 ms each. |
| **Metric** | time per evaluation (geometric mean) |
| **Hardware** | Apple M2 Pro |
| **OS** | macOS 26.5 |
| **Toolchain** | Rust 1.97.0 with lto = "fat" and codegen-units = 1, no target-cpu=native; Node v22.22.2 for the JS engines |
| **Measured** | 2026-07-17 |
| **Last commit** | 2026-10-22 |
| **Platforms** | Any Rust target; bindings for Node.js, WebAssembly, Python, Go, Java, .NET and PHP |
| **Install** | cargo add datalogic-rs |
| **Links** | [repository](https://github.com/goplasmatic/datalogic-rs) · [documentation](https://docs.rs/datalogic-rs) · [benchmark](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md) |

## Verdict

Over the suites both engines complete, datalogic-rs evaluates rules 28.1x faster than jsonlogic-rs and 83.6x faster than the reference json-logic-js, and is the fastest engine on every suite it runs; the best JS engine in compiled mode is 7.0x behind. The 10.3 ns headline geomean is flattered by rules the compiler folds to constants; the authors say data-dependent rules take 10-120 ns.

**Why tier A:** Runnable harness in the repository (cargo run --release -p datalogic-bench --bin compare), with machine, OS, Rust and Node versions and the release profile stated, and pairwise ratios computed only over suites both engines complete.

## Use it when

- Feature flags, pricing or eligibility rules stored as JSONLogic and evaluated per request
- The same rule must give identical results in Rust and in JS, Python or JVM services

## Skip it when

- Rules are evaluated rarely, where any engine is fast enough
- Large string slicing: on the 10 KB string suite the JS engines still win

## How it is fast

Rules compile once to an AST with opcode dispatch (no operator-name string matching at run time), constant subtrees are folded and repeated pure subexpressions shared, and evaluation runs inside a reusable memory arena instead of allocating per call.

## What it costs

- Takes a bump arena per evaluation context, which the caller manages
- The WebAssembly build pays about 88x native per call for string marshalling at the JS boundary

## Problems with the evidence

- All numbers are from the datalogic-rs authors on one Mac; no independent comparison was found
- The headline geomean includes rules folded to constants; the authors advise quoting the data-dependent figure
- The benchmark build uses fat LTO and one codegen unit, not necessarily the profile a user ships

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> **Captured:** 2026-07-17 at datalogic-rs 5.1.0 • **Apple M2 Pro (arm64)** macOS 26.5 (Tahoe)
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> Rust 1.97.0 • Node v22.22.2 • release build, no `target-cpu=native`
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> | geometric mean | 10.3 | 264.2 | 900.5 | 465.1 | 234.8 | 63.3 |
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> jsonlogic-rs 28.1x slower than dlrs:engine over 45 shared suites
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> json-logic-js 83.6x slower than dlrs:engine over 24 shared suites
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> json-logic-engine:compiled 7.0x slower than dlrs:engine over 37 shared suites
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> Geomeans across the 51 timed suites
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> The micro headline: single-digit nanoseconds for folded/scalar rules, 10-120 ns for context-dependent rules.
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> The Rust rows compile with the root workspace's `lto = "fat"`, `codegen-units = 1` release profile on the host CPU
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/tools/benchmark/BENCHMARK.md)

> Reproduce it yourself with `cargo run --release -p datalogic-bench --bin compare`.
>
> — [github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49c…](https://github.com/goplasmatic/datalogic-rs/blob/873e65279a9f42d948098fe49cf3ff7f8402423f/README.md)

</details>
