# unsynn (combinator parser for proc macros)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parser-combinator library for proc macros that parses only what you declare; a test macro built cold 2.2x faster than on syn and rebuilt 1.46x faster.

| | |
|---|---|
| **Beats** | syn 2 (with quote and proc-macro2) behind the same attribute macro |
| **Claimed result** | Cold build of a one-attribute proc-macro test project: 718.0 ms with unsynn vs 1.574 s with syn (2.19x). Warm rebuild after touching a file with a large macro input: 208.6 ms vs 304.8 ms (1.46x). The same macro as macro_rules!: 166.2 ms cold, 197.7 ms warm; hand-written on the bare proc_macro API: 267.9 ms cold (ratios derived from page data) |
| **Workload** | A small workspace with an attribute macro that prints the function name, implemented four ways (macro_rules!, bare proc_macro, syn with quote, unsynn); cold builds from clean and warm builds after touching main.rs, whose function body is a block of nested code repeated a hundred times. |
| **Metric** | build time |
| **Hardware** | Apple M4 Pro |
| **Toolchain** | rustc 1.86.0 (per the shell prompt in the article), dev profile |
| **Measured** | 2025-05 |
| **Last commit** | 2026-02-04 |
| **Platforms** | Any host that builds proc macros |
| **Install** | cargo add unsynn (in the proc-macro crate, in place of syn and quote) |
| **Links** | [repository](https://seed.pipapo.org/nodes/seed.pipapo.org/rad:z39WbeupErKS8TwbDS5yU8eZSa3C) · [documentation](https://docs.rs/unsynn) · [benchmark](https://fasterthanli.me/articles/the-virtue-of-unsynn) |

## Verdict

In a third-party test the same attribute macro written on unsynn built cold in 718.0 ms against 1.574 s on syn, and rebuilt after an edit in 208.6 ms against 304.8 ms because unsynn skips the input it doesn't need instead of parsing the full AST. The project is a micro-benchmark, and the same author shows that in a real tree the gain depends on getting syn off the critical path entirely.

**Why tier B:** Measured with hyperfine by Amos Wenger (fasterthanlime), who is not an unsynn author, with the machine and rustc version shown; he builds facet on unsynn and argues for leaving syn, and the test project's code is not linked.

## Use it when

- Writing a proc macro that needs a few landmarks in its input, not a full Rust AST
- Macros applied to large inputs, where syn's full parse runs on every rebuild
- Trees where you can keep syn out entirely, so its compile leaves the critical path

## Skip it when

- syn is already in the build through serde_derive, clap_derive, thiserror and similar; in the same article, eight crates in one tool's tree depended on syn directly
- A macro_rules! macro can do the job: it built faster than any proc macro in the same test
- You need syn's full grammar, error reporting and ecosystem (darling, synstructure)

## How it is fast

unsynn ships the combinator machinery but leaves out Rust's grammar: a macro declares only the pieces it cares about and passes everything else through as token trees. That makes the crate cheaper to compile than syn, and at expansion time it doesn't build a full AST of the input, which is what made syn slower on the warm rebuild where the macro's input was large.

## What it costs

- You write the grammar for what you parse
- Less help with spans and error messages than syn
- Smaller ecosystem than syn

## Problems with the evidence

- One micro project; the article doesn't link its code or state the unsynn version (unsynn was at 0.1 then and is 0.3.0 now)
- The author's larger-project estimate is hypothetical: making syn build twice as fast cut one tool's build by 10% in a simulated build graph
- The repository is hosted on Radicle; the crates.io page is used as the identifier

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Benchmark 3: syn, Time (mean ± σ): 1.574 s ± 0.004 s
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 4: unsynn Time (mean ± σ): 718.0 ms ± 1.9 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 1: decl Time (mean ± σ): 166.2 ms ± 4.0 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 2: manual Time (mean ± σ): 267.9 ms ± 3.0 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> It is undeniably lighter than syn. It is also doing fewer things, and that is also kind of the point.
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 1: decl Time (mean ± σ): 197.7 ms ± 3.6 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 3: syn, Time (mean ± σ): 304.8 ms ± 3.1 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> Benchmark 4: unsynn Time (mean ± σ): 208.6 ms ± 3.8 ms
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> The way this is measured is we touch the main.rs file and then rerun cargo build.
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> on an M4 Pro, I hope so
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

> the overall build time is reduced by a whopping 10%.
>
> — [fasterthanli.me/articles/the-virtue-of-unsynn](https://fasterthanli.me/articles/the-virtue-of-unsynn)

</details>
