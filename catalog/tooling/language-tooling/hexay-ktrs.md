# ktrs (Kotlin formatter and linter, against ktfmt and ktlint)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Native drop-in ktfmt and ktlint binaries with matching output; 16x-24x faster formatting and 31x-37x faster linting than the JVM tools on real projects, 4x-25x against a warmed JVM.

| | |
|---|---|
| **Beats** | ktfmt 0.65 and ktlint 2.0 run as JVM jars on JDK 21 (with ktfmt's published GraalVM native image alongside) |
| **Claimed result** | Median of 5 fresh-process runs on a Ryzen 7 9700X: format okhttp (617 files) 73 ms vs 1.13 s (ktfmt GraalVM) and 1.74 s (ktfmt JVM), 16x and 24x; format 7 projects (6,123 files) 298 ms vs 4.68 s and 4.70 s, 16x; lint okhttp 119 ms vs 4.41 s (ktlint), 37x; autocorrect okhttp 219 ms vs 42.73 s, 195x. JVM warmed up: format 73 ms vs 276 ms (4x), lint 119 ms vs 2.96 s (25x) |
| **Workload** | Formatting and linting real Kotlin projects (okhttp, 617 files; seven projects, 6,123 files) from the command line, plus single-file editor and pre-commit scenarios |
| **Metric** | wall time (median of 5 hyperfine runs), binary size, max RSS |
| **Hardware** | AMD Ryzen 7 9700X, 16 CPUs (shared with other work) |
| **OS** | Linux |
| **Toolchain** | ktrs 0.5.3 built with the dist profile (fat LTO, codegen-units = 1); JDK 21 for the jars; hyperfine 1.20+ |
| **Measured** | 2026-10-30 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Prebuilt binaries for Linux, macOS and Windows, a WebAssembly playground, and Gradle, Maven and editor integrations |
| **Install** | cargo install ktrs (or cargo binstall ktrs, Homebrew, npm) |
| **Links** | [repository](https://github.com/Hexay/ktrs) · [documentation](https://docs.rs/ktrs) · [benchmark](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/docs/performance.md) |

## Verdict

On a Ryzen 7 9700X, ktrs formatted okhttp 24x faster than the ktfmt jar and 16x faster than ktfmt's GraalVM native image, and linted it 37x faster than ktlint, with output matching ktfmt on 6,121 of 6,123 files. Against a fully warmed JVM the margin is still 4x for formatting and 25x for linting.

**Why tier A:** First-party, but the scenarios are scripted (tools/bench/public.sh, jvm-warm.sh), the CPU, JDK, ktrs version, release profile and date are stated, and a warmed-JVM table is published next to the fresh-process one.

## Use it when

- You run ktfmt or ktlint in pre-commit hooks, editors or CI and want the same output without a JVM
- You lint large Kotlin codebases, where ktlint's per-run cost is seconds to tens of seconds

## Skip it when

- You rely on third-party ktlint rule sets other than compose-rules; ktrs runs those through the real ktlint jar at JVM speed
- You need ktfmt or ktlint versions newer than the ones ktrs tracks (ktfmt 0.65, ktlint 2.0 and 1.8)

## How it is fast

A lossless Kotlin parser and the ported formatting and lint rules compiled ahead of time, so each invocation skips JVM start-up, class loading and a cold JIT, and files are processed on every core. The warmed-JVM comparison shows that the compiled code itself is still 4x (formatting) to 25x (linting) faster than ktfmt and ktlint at steady state.

## What it costs

- A reimplementation that has to track upstream formatting and rule changes to stay identical
- Custom ktlint rule sets other than compose-rules fall back to the JVM

## Problems with the evidence

- The benchmark machine was shared with other work and runs were not interleaved
- Single-file editor and pre-commit rows are bounds (<5 ms) dominated by hyperfine's shell correction
- ktfmt's GraalVM image was measured without PGO; the README notes a PGO build should do better
- A young project: first published to crates.io in September 2026 (0.5.x)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> runs of a **fresh process**, on one Linux machine (Ryzen 7 9700X, 16 CPUs, JDK 21).
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/README.md)

> | Format okhttp (617 files) | 73 ms | 1.13 s | 1.74 s | **16x** | **24x** | | Format okhttp, 1 core | 250 ms | 2.48 s | 6.81 s | **10x** | **27x** | | Format 7 projects (6,123 files) | 298 ms | 4.68 s | 4.70 s | **16x** | **16x** |
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/README.md)

> | 2.0: lint okhttp | 119 ms | 4.41 s | **37x** | | 2.0: lint 7 projects | 640 ms | 19.65 s | **31x** | | 2.0: autocorrect okhttp (`-F`) | 219 ms | 42.73 s | **195x** |
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/README.md)

> | Format (ktfmt) | 73 ms | 1.74 s | 276 ms | **4x** | | Lint (ktlint 2.0) | 119 ms | 4.41 s | 2.96 s | **25x** |
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/README.md)

> Byte-identical to ktfmt 0.65 on 6,121 of 6,123 real-world files (both   tools reject the other two).
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/README.md)

> All figures: ktrs 0.5.3, Ryzen 7 9700X, 16 CPUs, Linux, JDK 21, 2026-10-30. The machine is shared with other work.
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/docs/performance.md)

> lto = "fat" codegen-units = 1
>
> — [github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c…](https://github.com/Hexay/ktrs/blob/17b61172c54af8390fc7826e8dc6bacb00bf455c/Cargo.toml)

</details>
