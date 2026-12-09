# tidy (Prettier-compatible formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary Rust formatter that prints Prettier's output, checking a 12,071-file corpus in 280 ms against Prettier's 18.5 s.

| | |
|---|---|
| **Beats** | Prettier 3.9.9 (the default JavaScript/web formatter), with bun fmt 1.4.4, oxfmt 0.75.0 and dprint as other native formatters |
| **Claimed result** | All corpora but XML (12071 files, 25.8 MB): tidy 280.4 ms vs Prettier 18548.4 ms (66.15x), bun 569.0 ms (2.03x), oxfmt 1231.5 ms (4.39x), dprint 3474.3 ms (12.39x); tidy (1 thread) 661.3 ms; with embedded code formatted, tidy 285.7 ms vs Prettier 30902.0 ms (108.18x) |
| **Workload** | check (format and compare) every file of 12,071 JavaScript, TypeScript, JSON, CSS, HTML, Vue, Astro, Markdown, YAML, GraphQL and other files |
| **Metric** | wall time (mean of 10 runs in each order, 3 for Prettier) |
| **Hardware** | Apple M1 Max, 10 cores |
| **OS** | macOS 15.7.9 |
| **Toolchain** | cargo build --release (opt-level 3, fat LTO, codegen-units 1) |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-12-06 |
| **Platforms** | macOS, Linux, Windows binaries; Node binding and WebAssembly |
| **Install** | cargo binstall tidy (command) or cargo add tidy (library) |
| **Links** | [repository](https://github.com/lukeed/tidy) · [documentation](https://docs.rs/tidy) · [benchmark](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md) |

## Verdict

Checking a 12,071-file corpus of every language but XML takes 280.4 ms against 18548.4 ms for Prettier (66.15x) and 569.0 ms for bun fmt, the next fastest; tidy on one thread still takes 661.3 ms, about 28x faster than Prettier (derived from page data). The output matches Prettier on 100% of 3,906 JavaScript files and 3,308 of 3,309 TypeScript files.

**Why tier A:** First-party, but the benchmark scripts and full result tables are in the repository with the date, commit, machine, OS, every tool version and the run count; the release profile (fat LTO, one codegen unit) is in Cargo.toml.

## Use it when

- Formatting large repositories or running format checks in CI and git hooks where Prettier is slow
- You want Prettier's style for many languages from one binary

## Skip it when

- You depend on Prettier plugins tidy does not reimplement
- You need output identical to Prettier in the places tidy deviates on purpose (listed in docs/deviations.md)

## How it is fast

Native parsers and printers for each language (porting work from Prettier, Biome, oxc and dprint) run in parallel across files, with no Node runtime or plugin loading.

## What it costs

- A reimplementation: formatting fixes land in tidy rather than upstream Prettier

## Problems with the evidence

- tidy uses all 10 cores while the Prettier CLI is effectively single-threaded; one-thread tidy is about 28x faster rather than 66x
- First-party benchmark on one machine

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> On a 12,000-file corpus of every language (except XML), tidy checks everything in 280ms. bun fmt takes 569ms. oxfmt 1.2s. Prettier 18.5s.
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/readme.md)

> 100% of 3,906 JavaScript files and 3,308 of 3,309 TypeScript files in the bench corpus (with JSDoc formatting off)
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/readme.md)

> 12071 files, 25.8 MB. Each tool checks every file. A time is the mean of 10 runs in each order, or 3 for Prettier.
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | tidy            |     280.4 ms |        1.00x |    285.7 ms |        1.00x |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | bun             |     569.0 ms |        2.03x |    609.3 ms |        2.13x |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | tidy (1 thread) |     661.3 ms |        2.36x |    819.5 ms |        2.87x |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | oxfmt           |    1231.5 ms |        4.39x |   2385.1 ms |        8.35x |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | dprint          |    3474.3 ms |       12.39x |             |              |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> | prettier        |   18548.4 ms |       66.15x |  30902.0 ms |      108.18x |
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> - Date: 2026-11-03
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> - Machine: Apple M1 Max, 10 cores, macOS 15.7.9
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> bun fmt 1.4.4, oxfmt 0.75.0
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

> Prettier 3.9.9
>
> — [github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d1748166…](https://github.com/lukeed/tidy/blob/872bc47fc5a8ba36c6def71808a4601d17481669/bench/results/format/all-but-xml.md)

</details>
