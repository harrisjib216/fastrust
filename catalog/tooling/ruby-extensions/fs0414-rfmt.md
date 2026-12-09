# rfmt (Ruby code formatter in Rust, against RuboCop)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> An opinionated Ruby formatter that parses with prism and formats in Rust; its RuboCop comparison measures CLI startup (120 ms vs 800 ms) on unequal work and is now marked historical by its authors.

| | |
|---|---|
| **Beats** | RuboCop 1.82.1 run from the command line on the same directories (exact flags not published) |
| **Claimed result** | Cold CLI, 5 runs, rfmt 1.3.3 vs RuboCop 1.82.1 on Darwin 23.6.0 arm64, Ruby 3.4.8: 9 files ~1,000 lines 122ms vs 798ms (6.54x); 9 files ~1,700 lines 120ms vs 797ms (6.62x); 35 files ~4,200 lines 122ms vs 798ms (6.57x). In-process, rfmt's own pipeline: 4.28 ms/file before native parsing, 0.19 ms/file after |
| **Workload** | Formatting (rfmt) versus running RuboCop on Rails-style models and library directories of 9 to 35 files |
| **Metric** | cold command-line wall-clock time (average of 5 runs) |
| **Hardware** | Apple Silicon (arm64; model not stated) |
| **OS** | macOS (Darwin 23.6.0) |
| **Toolchain** | Ruby 3.4.8; rfmt 1.3.3; RuboCop 1.82.1 |
| **Measured** | 2026-01-17 |
| **Last commit** | 2026-07-22 |
| **Platforms** | CRuby via rb_sys; parsing with the ruby-prism crate (prism statically linked) |
| **Install** | bundle add rfmt |
| **Links** | [repository](https://github.com/fs0414/rfmt) · [documentation](https://rubygems.org/gems/rfmt) · [benchmark](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md) |

## Verdict

The published comparison has rfmt 1.3.3 at about 120 ms against about 798 ms for RuboCop (6.54x to 6.62x), but both times are flat from 1,000 to 4,200 lines, so they measure process startup rather than formatting. RuboCop also runs its linting cops, which rfmt does not, the scripts were never committed, and the project now labels the table historical and not reproducible. The current in-process numbers (0.19 ms per file) compare rfmt only with its own earlier pipeline.

**Why tier C:** First-party, with OS, CPU family, Ruby and tool versions and date stated, but the comparison scripts were in an uncommitted local directory.

## Use it when

- You want an automatic formatter (layout only) for Ruby and can adopt its style
- You format from an editor or a long-running process, where the per-file cost is well under a millisecond

## Skip it when

- You need RuboCop's lint and style checks: rfmt does not provide them
- You choose a tool for speed on the strength of the 6.5x figure: it compares startup times on different work

## How it is fast

Parsing (ruby-prism crate) and formatting both run inside the native extension, so a file costs about 0.19 ms in-process. Cold CLI time is Ruby VM and Bundler startup, which RuboCop pays too, plus loading RuboCop's hundreds of cops.

## What it costs

- A native extension to build per platform
- Fewer configuration options than RuboCop's layout cops

## Problems with the evidence

- Times are flat across input sizes for both tools, so they measure startup
- RuboCop's command line and cop set for the comparison are not published; it lints as well as formats
- The comparison scripts were never committed; the project calls the numbers historical and not reproducible
- Measured on rfmt 1.3.3, before the native-parsing rewrite

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Everything below was measured before the native parsing migration, with rfmt 1.3.3. It compares cold CLI wall-clock time, which is dominated by VM startup for both tools. The benchmark scripts lived in a local `tmp/` directory and are not part of the repository, so these numbers are kept for historical context only and cannot be reproduced from a checkout.
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> - OS: Darwin 23.6.0 - CPU: arm64 (Apple Silicon) - Ruby: 3.4.8
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> - rfmt: 1.3.3 - RuboCop: 1.82.1
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> - Runs per test: 5 - Metrics collected: Average, Median, Standard Deviation - Test date: 2026-01-17
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> | 9 | ~1,000 | 122ms | 798ms | 6.54x | | 9 | ~1,700 | 120ms | 797ms | 6.62x | | 35 | ~4,200 | 122ms | 798ms | 6.57x |
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> | Before native parsing (Ruby Prism parse + JSON handoff to Rust; historical, not reproducible from this checkout) | 4.28 ms/file | | After (parsing and formatting in Rust) | 0.19 ms/file |
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/docs/benchmark.md)

> **Note**: rfmt focuses on code formatting, while RuboCop provides additional code quality analysis.
>
> — [github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cb…](https://github.com/fs0414/rfmt/blob/a34f67f1d95d5c921354b8200365f3307ac14cbd/README.md)

</details>
