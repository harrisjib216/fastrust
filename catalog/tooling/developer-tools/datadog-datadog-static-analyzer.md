# datadog-static-analyzer (Datadog's Rust rewrite of the Codiga static analyzer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (tree-sitter parsing, rules in JavaScript run on deno_core/V8)` · `Apache-2.0` · 🟢 active

> Datadog's static analyzer rewritten from Java to Rust; Datadog reports 3x faster analysis and 10x less memory, alongside a parser and JS-runtime swap.

| | |
|---|---|
| **Beats** | Datadog's previous static analyzer in Java (from the Codiga acquisition), running rules through GraalVM's JavaScript engine |
| **Claimed result** | "the migration tripled our performance and resulted in a tenfold reduction in memory usage"; "on average, analysis time for a repository had been reduced by a factor of three" |
| **Workload** | Static analysis of customer repositories (Python, JavaScript and TypeScript rules at the time) in CI |
| **Metric** | time (analysis time per repository) and memory |
| **Measured** | 2024-05 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Linux, macOS and Windows binaries from the releases page |
| **Install** | brew install datadog-static-analyzer, or download a release binary |
| **Links** | [repository](https://github.com/DataDog/datadog-static-analyzer) · [documentation](https://docs.datadoghq.com/static_analysis) · [benchmark](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/) |

## Verdict

Datadog reports the Rust rewrite tripled performance (average analysis time per repository down by a factor of three) and cut memory tenfold. That is plausible, but it is a single internal number with no data, and the rewrite also changed the stack: Rust was chosen to get full tree-sitter support (pattern queries the Java binding lacked), and the JavaScript rule runtime moved from GraalVM to deno_core on V8. The gain cannot be attributed to the language.

**Why tier C:** First-party blog post; "internal tests" with no repositories, hardware, versions or raw timings published, though the analyzer itself is open source and runnable.

## Use it when

- You run Datadog Code Analysis or want a standalone multi-language static analyzer binary in CI without a JVM

## Skip it when

- You are looking for evidence that Rust itself makes analyzers 3x faster: the parser, query engine and JS runtime all changed in the same rewrite

## How it is fast

A single native binary parses source with tree-sitter and uses tree-sitter's pattern queries to find candidate nodes before running JavaScript rules in an embedded V8 (deno_core), instead of a JVM process with GraalVM running the rules. No JVM startup also helps in CI, where it no longer has to be installed on every run.

## What it costs

- Rules are still JavaScript executed in an embedded V8, so rule-heavy analysis keeps a JS runtime cost

## Problems with the evidence

- One averaged number from internal tests; no benchmark repositories, hardware or versions
- The post says the tree-sitter core libraries are implemented in Rust; tree-sitter's runtime is C, with Rust bindings
- The migration swapped GraalVM for deno_core/V8 at the same time, so the language and runtime effects are mixed

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> We observed that the migration tripled our performance and resulted in a tenfold reduction in memory usage
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> internal tests showed that after migrating, on average, analysis time for a repository had been reduced by a factor of three
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> Published May 23, 2024
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> Codiga's static analyzer was written in Java and supported code analysis for Python, JavaScript, and TypeScript
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> it did not support Tree-sitter pattern matching , which is mandatory for optimizing the speed of the analyzer.) The Tree-sitter core libraries are implemented in Rust
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> The JavaScript execution layer was implemented using the polyglot features of GraalVM
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> For the JavaScript runtime used to execute the code for static analysis rules, we migrated from GraalVM to deno
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> does not need the JVM to run, which reduces setup time on every commit
>
> — [datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-…](https://www.datadoghq.com/blog/engineering/how-we-migrated-our-static-analyzer-from-java-to-rust/)

> datadog-static-analyzer is the static analyzer engine for Datadog [static analysis](https://www.datadoghq.com/code-analysis/).
>
> — [github.com/DataDog/datadog-static-analyzer/blob/9fc07f1bffb12d39493…](https://github.com/DataDog/datadog-static-analyzer/blob/9fc07f1bffb12d394939ff052c81d2caf5ee2831/README.md)

> brew install datadog-static-analyzer
>
> — [github.com/DataDog/datadog-static-analyzer/blob/9fc07f1bffb12d39493…](https://github.com/DataDog/datadog-static-analyzer/blob/9fc07f1bffb12d394939ff052c81d2caf5ee2831/README.md)

</details>
