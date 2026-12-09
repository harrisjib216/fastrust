# asmble rust-regex (Rust regex compiled to WebAssembly, then to JVM bytecode)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Kotlin (asmble) and Rust (the regex library)` · `MIT` · 🟡 stale

> Rust's regex crate run on the JVM via WebAssembly; it beat java.util.regex on 6 of 16 patterns in 2017, by up to 11.7x, and lost the other 10, by up to 37x.

| | |
|---|---|
| **Beats** | java.util.regex.Pattern on Zulu JDK 8, with the same patterns and text |
| **Claimed result** | Searching a Mark Twain corpus, throughput in ops/s, Rust regex via asmble vs java.util.regex: Twain 55.012 vs 29.756, Huck[a-zA-Z]+\|Saw[a-zA-Z]+ 56.079 vs 4.774, Tom\|Sawyer\|Huckleberry\|Finn 14.388 vs 2.633, but (?i)Twain 1.333 vs 6.181, \b\w+nn\b 0.131 vs 2.703 and \p{Sm} 0.592 vs 22.156; "Rust is faster in 6 and Java is faster in the other 10" |
| **Workload** | Match counting over a Mark Twain text with 16 precompiled patterns (from the Rust regex benchmark suite), the string preloaded into wasm memory |
| **Metric** | throughput (JMH ops/s, higher is better) |
| **Hardware** | HP laptop, 1.8GHz Intel Core i7-8550U |
| **OS** | Windows 10 |
| **Toolchain** | Zulu JDK 8, JMH 3 forks x 5 warmup x 5 measurement iterations; regex 0.2 built for wasm (rustc version not stated) |
| **Measured** | 2017-12 |
| **Last commit** | 2023-06-16 |
| **Platforms** | JVM 8+ |
| **Install** | Build the example with gradle from the asmble repository (examples/rust-regex); not published as a library |
| **Links** | [repository](https://github.com/cretz/asmble) · [documentation](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md) · [benchmark](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md) |

## Verdict

The author's JMH run shows the Rust engine, compiled to wasm and then to JVM bytecode by asmble, faster than java.util.regex on 6 of 16 patterns, by a lot on literals and alternations (56.079 vs 4.774 ops/s for Huck[a-zA-Z]+|Saw[a-zA-Z]+, 14.388 vs 2.633 for Tom|Sawyer|Huckleberry|Finn), and slower on the other 10, sometimes by 20x or more (\b\w+nn\b 0.131 vs 2.703, \p{Sm} 0.592 vs 22.156). The author's own conclusion is to use a JVM library if you can. The Rust side is regex 0.2 from 2017; regex 1.9 (2023) rewrote the engine internals, so the slow rows are likely out of date, but nobody has re-run them.

**Why tier C:** Runnable JMH benchmark in the repository with the hardware, JDK and JMH settings stated; the Rust toolchain version is not, and the only run is the author's.

## Use it when

- You must reuse a Rust library on the JVM without JNI and its workload resembles the literal-heavy rows.

## Skip it when

- A JVM regex library will do: the author recommends it, and Java won 10 of 16 patterns.
- Patterns use Unicode classes, word boundaries or case-insensitive literals, where the 2017 engine was several times slower.

## How it is fast

asmble compiles the wasm module ahead of time into a JVM class, so the Rust regex engine (Aho-Corasick and memchr prefilters for literals, a lazy DFA otherwise) runs as JIT-compiled bytecode over a ByteBuffer heap. Patterns with literal prefixes or alternations of literals benefit; Unicode classes, word boundaries and bounded repetitions hit slow paths in the 2017 engine.

## What it costs

- All wasm memory lives in a ByteBuffer, with build complexity and security concerns the author lists.
- Pattern compilation time was not measured.

## Problems with the evidence

- One machine, one run, by the author of the wasm compiler.
- [a-q][^u-z]{13}x was excluded because Rust was very slow on it.
- Rust side is regex 0.2; the crate's internals were rewritten in 1.9 (2023), and the comparison has not been repeated.
- Speedup ratios (11.7x, 37x) are derived from page data.

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> RegexBenchmark.javaRegexCheck                                Twain  thrpt   15  29.756 ± 1.169  ops/s     RegexBenchmark.rustRegexCheck                                Twain  thrpt   15  55.012 ± 0.677  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> RegexBenchmark.javaRegexCheck                            (?i)Twain  thrpt   15   6.181 ± 0.560  ops/s     RegexBenchmark.rustRegexCheck                            (?i)Twain  thrpt   15   1.333 ± 0.029  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> RegexBenchmark.javaRegexCheck           Huck[a-zA-Z]+|Saw[a-zA-Z]+  thrpt   15   4.774 ± 0.330  ops/s     RegexBenchmark.rustRegexCheck           Huck[a-zA-Z]+|Saw[a-zA-Z]+  thrpt   15  56.079 ± 0.487  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> RegexBenchmark.javaRegexCheck                            \b\w+nn\b  thrpt   15   2.703 ± 0.086  ops/s     RegexBenchmark.rustRegexCheck                            \b\w+nn\b  thrpt   15   0.131 ± 0.001  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> RegexBenchmark.javaRegexCheck          Tom|Sawyer|Huckleberry|Finn  thrpt   15   2.633 ± 0.033  ops/s     RegexBenchmark.rustRegexCheck          Tom|Sawyer|Huckleberry|Finn  thrpt   15  14.388 ± 0.138  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> RegexBenchmark.javaRegexCheck                               \p{Sm}  thrpt   15  22.156 ± 0.406  ops/s     RegexBenchmark.rustRegexCheck                               \p{Sm}  thrpt   15   0.592 ± 0.005  ops/s
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> I ran this on a Win 10 box, 1.8GHz i7-8550U HP laptop. I used latest Zulu JDK 8.
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> Of the ones tested, Rust is faster in 6 and Java is faster in the other 10. And where Rust is faster, it is much   faster.
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> If given the choice, use a JVM language of course
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/README.md)

> regex = "0.2"
>
> — [github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c9…](https://github.com/cretz/asmble/blob/82a5df2eace499e7b0fa52258d3cb46be833c92f/examples/rust-regex/Cargo.toml)

> This release marks the end of a [years long rewrite of the regex crate internals](https://github.com/rust-lang/regex/issues/656).
>
> — [github.com/rust-lang/regex/blob/fde4946d4a3cb367338a21493ec91ec7106…](https://github.com/rust-lang/regex/blob/fde4946d4a3cb367338a21493ec91ec7106a12b4/CHANGELOG.md)

</details>
