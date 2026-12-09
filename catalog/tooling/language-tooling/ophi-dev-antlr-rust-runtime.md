# antlr-rust-runtime (ANTLR v4 runtime and parser generator for Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust ANTLR v4 runtime and code generator; generated parsers ran 2.2x to 3.3x faster than the Go runtime on Java, C# and Trino SQL files, 30x on Kotlin.

| | |
|---|---|
| **Beats** | The upstream ANTLR 4 Go runtime (github.com/antlr4-go/antlr/v4 v4.13.1) running the same grammars-v4 grammars; in the announcement, also the C++ and TypeScript runtimes |
| **Claimed result** | Rust vs Go parse time, geomean of per-fixture go/rust ratios: Kotlin (4 fixtures) 30.336x, Java (4) 3.166x, C# (4) 2.177x, Trino SQL (5) 3.311x. Announcement: "~2.4× faster than the TypeScript runtime" on Oracle's MySQL grammar. |
| **Workload** | Parsing source files taken from JetBrains Kotlin, kotlinx.coroutines and Ktor (Kotlin), dotnet/wpf and Mono (C#), DataFixerUpper, Bazel, Closure Compiler and Trino (Java), and TPC-DS/TPC-H queries (Trino SQL) with grammars-v4 grammars and ANTLR 4.13.2-generated parsers |
| **Metric** | parse time ratio (Go / Rust), geometric mean per language |
| **Toolchain** | Rust stable, --release; ANTLR 4.13.2 tool; Go runtime v4.13.1 |
| **Measured** | 2026-07 |
| **Last commit** | 2026-09-04 |
| **Platforms** | Any Rust target; MSRV 1.95 |
| **Install** | cargo add antlr-rust-runtime |
| **Links** | [repository](https://github.com/ophi-dev/antlr-rust-runtime) · [documentation](https://docs.rs/antlr-rust-runtime) · [benchmark](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/README.md) |

## Verdict

The README reports generated Rust parsers 2.177x to 30.336x faster than the Go runtime (geomean per language over 4 to 5 real-world fixtures), but the 30x Kotlin figure is an outlier that points at the Go runtime's prediction cost on that grammar rather than a typical gain, no machine is stated, and the comparison is against Go rather than ANTLR's fastest runtime. The forum claim of edging out the C++ runtime on a MySQL grammar is only in an external pull request, which the announcement itself calls indicative.

**Why tier C:** First-party; the harness (tools/parse-bench/run.py), fixture manifest and commands are public and an AST-parity gate is available, but the README results give no hardware, iteration count or date for the table.

## Use it when

- You have an existing ANTLR v4 grammar (for example from grammars-v4) and need a Rust parser for it
- You are replacing a Go or TypeScript ANTLR parser in a service and want the same grammar

## Skip it when

- You are writing a new grammar from scratch, where tree-sitter or a hand-written parser may be simpler
- You need full support for target-specific grammar actions that its pattern library does not translate

## How it is fast

The generator emits Rust rule bodies dispatched through a function-pointer table instead of interpreting the ATN for every rule, keeps adaptive prediction in the runtime for the remaining decisions, and uses compiled lexer DFAs, so most parsing runs as straight-line generated code.

## What it costs

- Grammars with embedded target-language actions need translation patterns or hooks
- Generated recognizers track runtime revisions and may need regenerating to pick up changes

## Problems with the evidence

- No hardware or run settings are given for the README table
- The Kotlin 30x geomean is far above the other languages and likely reflects the Go runtime's behaviour on that grammar
- The C++ and TypeScript comparisons in the announcement live in a third-party benchmark pull request, single machine
- Pre-1.0 (0.34.0); some C# fixtures still produce different trees from Go without the AST gate

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> `tools/parse-bench/` benchmarks parse throughput of the generated Rust parsers against the upstream Go runtime (`github.com/antlr4-go/antlr/v4`)
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/README.md)

> geometric mean of the per-fixture `go ÷ rust` parse-time ratios in each language group
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/README.md)

> | Kotlin   | 4        | 30.336x                 | | Java     | 4        | 3.166x                  | | C#       | 4        | 2.177x                  | | Trino SQL | 5       | 3.311x                  |
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/README.md)

> Prefer that gate for fair comparisons; some C# Mono fixtures still diverge today
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/README.md)

> - Kotlin: JetBrains Kotlin, kotlinx.coroutines, Ktor. - C#: dotnet/wpf, Mono. - Java: Mojang DataFixerUpper, Bazel, Google Closure Compiler, Trino.
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/tools/parse-bench/README.md)

> GO_ANTLR_RUNTIME = "v4.13.1"
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/tools/parse-bench/run.py)

> so the untouched-grammar lane routes through generated # rule bodies instead of the ATN interpreter.
>
> — [github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d48…](https://github.com/ophi-dev/antlr-rust-runtime/blob/826518d1f326b77ad094d4871d001144adfd8ba1/tools/parse-bench/run.py)

> it edges out the C++ runtime overall and is ~2.4× faster than the TypeScript runtime
>
> — [users.rust-lang.org/t/antlr-rust-runtime-a-pure-rust-antlr-v4-runti…](https://users.rust-lang.org/t/antlr-rust-runtime-a-pure-rust-antlr-v4-runtime-parser-generator/141363)

> single-box comparison, so treat it as indicative rather than a leaderboard
>
> — [users.rust-lang.org/t/antlr-rust-runtime-a-pure-rust-antlr-v4-runti…](https://users.rust-lang.org/t/antlr-rust-runtime-a-pure-rust-antlr-v4-runtime-parser-generator/141363)

</details>
