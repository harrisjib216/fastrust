# cargo-llvm-cov (code coverage)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate.

| | |
|---|---|
| **Beats** | cargo-tarpaulin, the longest-standing Rust coverage tool (version and engine not stated; its default on Linux x86_64 is ptrace) |
| **Claimed result** | Seconds for cargo clean followed by the coverage run, at 100, 1000 and 10000 tests: llvm-cov 0.4845, 1.2965 and 10.611 vs tarpaulin 0.689, 1.9045 and 15.587; plain cargo test 0.2625, 1.0335 and 9.3525. Overhead ratio over cargo test: llvm-cov 1.85, 1.25 and 1.13 vs tarpaulin 2.62, 1.84 and 1.67. cargo-llvm-cov 1.42x, 1.47x and 1.47x faster (ratios derived from page data) |
| **Workload** | A 148-line todo-list crate with no dependencies, plus a generated tests.rs of 100, 1000 or 10000 trivial #[test] functions; each measurement runs cargo clean, then `time cargo test`, `cargo llvm-cov --tests` or `cargo tarpaulin --tests`, reading the real time; averaged over 2 runs |
| **Metric** | time (wall clock, build plus test run) |
| **Toolchain** | Not stated; both tools installed with cargo install at the time (July 2024), Python 3.12 driver script |
| **Measured** | 2024-07 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS and Windows (any target rustc's -C instrument-coverage supports); needs the llvm-tools-preview rustup component |
| **Install** | cargo install cargo-llvm-cov --locked (or cargo binstall, or taiki-e/install-action in CI); rustup component add llvm-tools-preview |
| **Links** | [repository](https://github.com/taiki-e/cargo-llvm-cov) · [documentation](https://docs.rs/crate/cargo-llvm-cov/latest) · [benchmark](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md) |

## Verdict

The only head-to-head numbers found come from a small third-party script: on a 148-line toy crate with 100 to 10,000 generated tests, cargo llvm-cov --tests took 0.4845 s, 1.2965 s and 10.611 s against tarpaulin's 0.689 s, 1.9045 s and 15.587 s, about 1.4x to 1.5x faster, and its overhead over a plain cargo test was 1.13x to 1.85x against tarpaulin's 1.67x to 2.62x (ratios derived from page data). Each time starts from cargo clean, so it is mostly compile time, the tool versions and hardware are not given, and it is two runs on one synthetic crate, so it says little about real workspaces.

**Why tier B:** Independent of both tools' authors, and the script and crate are public, but the hardware, OS, Rust version and tool versions are not stated and the published table is labelled as example output.

## Use it when

- Coverage in CI on macOS, Windows or non-x86_64 Linux, where tarpaulin's ptrace engine is not available
- You want region and branch coverage that matches what rustc instrumented, or coverage of proc macros, doctests (nightly) or nextest runs

## Skip it when

- You already run tarpaulin with --engine llvm: both then use the same rustc instrumentation, and the measured gap was against an unstated engine and a 2024 tarpaulin
- You expect the toy-crate ratio to carry over to a large workspace: no published numbers cover one

## How it is fast

cargo-llvm-cov builds with rustc's -C instrument-coverage, so counters are compiled into the test binaries and written to profraw files as they run, then merged and reported by llvm-profdata and llvm-cov from the llvm-tools component. It instruments only the workspace crates and runs cargo test (or nextest) directly. tarpaulin's default Linux engine instead runs each test binary under ptrace, like a debugger, with breakpoints on source lines that stop the process and hand control to the tracer; its LLVM engine parses the profraw files in its own Rust code, which its author sped up in 2025.

## What it costs

- Needs the llvm-tools-preview component, whose LLVM must match rustc's
- Instrumented builds are separate from normal builds and take longer to compile

## Problems with the evidence

- The only comparison found: one academic group's script on a synthetic crate, averaged over two runs, with the numbers shown as example output in its README
- Every measurement starts from cargo clean, so most of each time is compiling the crate and its generated tests, not running them
- Tool versions, tarpaulin's engine, Rust version, hardware and OS are not stated; tarpaulin defaulted to ptrace on Linux x86_64 then and now
- Tarpaulin's LLVM-engine report generation got much faster in May 2025 (from about 41 minutes to 2.5 minutes on polars, by its author's account), after this comparison

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> This repository contains a simple benchmark to compare the performance of coverage analysis tools for Rust and C++.
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md)

> In the example below, we collect coverage for workloads with 100, 1000 and 10000 tests with each     test-suite execution time being averaged over `2` runs for C++ and Rust.
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md)

> │ Rust (llvm-cov)  │ 0.4845 ± 0.0021 │ 1.2965 ± 0.0516 │ 10.611 ± 0.0608 │    │ Rust (tarpaulin) │ 0.689 ± 0.0198  │ 1.9045 ± 0.0078 │ 15.587 ± 0.0099 │
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md)

> │ Rust     │ 0.2625 ± 0.0191 │ 1.0335 ± 0.0035 │ 9.3525 ± 0.1025 │
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md)

> │ Rust (llvm-cov)  │  1.85 │   1.25 │    1.13 │    │ Rust (tarpaulin) │  2.62 │   1.84 │    1.67 │
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/README.md)

> f"time cargo {rust_coverage_tool} --tests 2>/dev/null",
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/main.py)

>             "cargo clean",             check_returncode=0         )         output = su.bash.run(             f"time cargo {rust_coverage_tool} --tests 2>/dev/null",
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/main.py)

> pattern = r"real\s+(\d+)m([\d.]+)s"
>
> — [github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487…](https://github.com/EngineeringSoftware/rustlang-coverage-study/blob/8e4d487ebc2ea64324e9b6658ee7d1a2f8ab2ee9/main.py)

> Fast because it only instrument necessary crates and does not introduce extra layers between rustc, cargo, and llvm-tools.
>
> — [github.com/taiki-e/cargo-llvm-cov/blob/72dbaf99c6db8ca85e6f85bf0179…](https://github.com/taiki-e/cargo-llvm-cov/blob/72dbaf99c6db8ca85e6f85bf01796a679a3f6d23/README.md)

> On Linux, Tarpaulin's default tracing backend is still Ptrace and will only work on x86\_64 processors.
>
> — [github.com/xd009642/tarpaulin/blob/db623fbf171a4425f2242783b441ac67…](https://github.com/xd009642/tarpaulin/blob/db623fbf171a4425f2242783b441ac670bd999a6/README.md)

> real 41m34.411s
>
> — [xd009642.github.io/2025/05/08/Tarpaulins-Week-of-Speed/](https://xd009642.github.io/2025/05/08/Tarpaulins-Week-of-Speed/)

> real 2m24.941s
>
> — [xd009642.github.io/2025/05/08/Tarpaulins-Week-of-Speed/](https://xd009642.github.io/2025/05/08/Tarpaulins-Week-of-Speed/)

</details>
