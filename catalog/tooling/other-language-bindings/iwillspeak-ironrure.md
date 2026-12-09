# IronRure (Rust regex crate for .NET via rure)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `C# P/Invoke bindings over the Rust regex crate's C API (rure)` · `MIT` · 🟢 active

> Rust's regex engine for .NET, 3.6-67x faster than compiled .NET 5 Regex in its 2021 benchmark, a gap not re-measured against the rewritten .NET 7+ engine.

| | |
|---|---|
| **Beats** | System.Text.RegularExpressions.Regex on .NET 5 (with RegexOptions.Compiled), with IronRe2 as a peer |
| **Claimed result** | Mean μs, .NET Regex (Compiled) vs IronRure: .{0,3(...)inah) 30,187.8 vs 453.5; ([A-Z(...)zA-Z] 1,568.7 vs 432.5; Alice\|Adventure 1,037.7 vs 188.6; [a-zA-Z]+ing 5,811.0 vs 536.6; \b(\w+)-legged 5,498.0 vs 379.3 (Unicode 6,493.3); IronRe2 0.02-0.62 of .NET |
| **Workload** | Finding all case-insensitive matches of six patterns in the text of Alice's Adventures in Wonderland |
| **Metric** | mean time (BenchmarkDotNet DefaultJob) |
| **Hardware** | Intel Core i7-10750H @ 2.60 GHz (6 cores) |
| **OS** | Fedora 34 |
| **Toolchain** | .NET SDK 5.0.203 (.NET 5.0.6, RyuJIT x64), BenchmarkDotNet 0.13.0; Rust version not stated |
| **Measured** | 2021 |
| **Last commit** | 2026-04-07 |
| **Platforms** | .NET Standard on Windows, Linux and macOS (IronRure.Batteries native packages) |
| **Install** | dotnet add package IronRure |
| **Links** | [repository](https://github.com/iwillspeak/IronRure) · [documentation](https://www.nuget.org/packages/IronRure) · [benchmark](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md) |

## Verdict

The only published run is from .NET 5.0.6 in 2021: there IronRure found all matches in Alice in Wonderland 3.6-67x faster than compiled .NET Regex (453.5 vs 30,187.8 μs on a bounded-repetition alternation, 188.6 vs 1,037.7 μs on Alice|Adventure), but Unicode mode was slower than .NET on \b(\w+)-legged (6,493.3 vs 5,498.0 μs). .NET 7 and later rewrote much of the regex engine (vectorised literal search, a source generator and a non-backtracking mode), and the benchmark project now targets net9.0 without republished numbers, so the size of today's gap is unknown.

**Why tier A:** First-party, but a BenchmarkDotNet project is in the repository and the output states the CPU, OS, .NET SDK and runtime; it is five years old.

## Use it when

- Many patterns with bounded repetition or alternation over large texts, where backtracking engines degrade
- You need linear-time matching guarantees on untrusted patterns on older .NET

## Skip it when

- On .NET 7+, before measuring against RegexOptions.NonBacktracking or source-generated regexes
- Patterns needing backreferences or lookaround, which the Rust engine does not support
- Unicode-aware word boundaries, where it was slower than .NET in the published run

## How it is fast

Matching runs in the Rust regex crate's finite-automata engines with SIMD literal prefilters, which never backtrack, while .NET 5's Regex was a backtracking engine; results are marshalled back as match offsets.

## What it costs

- Native binaries per platform
- Different regex syntax and feature set from .NET Regex

## Problems with the evidence

- Published numbers are from .NET 5.0.6 (2021); .NET's regex engine has changed substantially since
- Six patterns over one English text

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> BenchmarkDotNet=v0.13.0, OS=fedora 34 Intel Core i7-10750H CPU 2.60GHz, 1 CPU, 12 logical and 6 physical cores .NET SDK=5.0.203   [Host]     : .NET 5.0.6 (5.0.621.26201), X64 RyuJIT
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |          **DotnetRegex** | **.{0,3(...)inah) [35]** | **30,187.8 μs** |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |            RustRegex | .{0,3(...)inah) [35] |    453.5 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |          **DotnetRegex** | **([A-Z(...)zA-Z] [39]** |  **1,568.7 μs** |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |            RustRegex | ([A-Z(...)zA-Z] [39] |    432.5 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |          **DotnetRegex** |      **Alice|Adventure** |  **1,037.7 μs** |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |            RustRegex |      Alice|Adventure |    188.6 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |          **DotnetRegex** |         **[a-zA-Z]+ing** |  **5,811.0 μs** |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |            RustRegex |         [a-zA-Z]+ing |    536.6 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |          **DotnetRegex** |       **\b(\w+)-legged** |  **5,498.0 μs** |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |            RustRegex |       \b(\w+)-legged |    379.3 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |     RustRegexUnicode |       \b(\w+)-legged |  6,493.3 μs |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |             Re2Regex | .{0,3(...)inah) [35] |    625.6 μs |   6.18 μs |   5.78 μs |  0.02 |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> |             Re2Regex | Alice(...)Alice [37] |    569.4 μs |   3.58 μs |   2.99 μs |  0.62 |
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/README.md)

> <TargetFrameworks>net9.0</TargetFrameworks>
>
> — [github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27…](https://github.com/iwillspeak/IronRure/blob/9e373509ab60071ec4c46be0de96b27b64f752e8/bench/Alice/Alice.csproj)

</details>
