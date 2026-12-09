# Sonicop (RuboCop-compatible Ruby linter and formatter in Rust, shipped as a gem)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (tree-sitter-ruby grammar)` · `MIT` · 🟢 active

> A Rust reimplementation of RuboCop's 609 cops that linted five large Ruby codebases 5.9-9.3x faster in parallel and 4.3-6.3x faster single-process.

| | |
|---|---|
| **Beats** | RuboCop 1.92.1 on Ruby 4.0.8 with YJIT, default config, JSON formatter, --parallel with a fresh cache (and single-process with --cache false) |
| **Claimed result** | README, seconds fastest / median (RuboCop parallel vs Sonicop parallel; RuboCop single vs Sonicop single): rails/rails 65.37 vs 11.04, 114.81 vs 26.60; rubocop/rubocop 34.98 vs 3.81, 57.54 vs 9.37; mastodon 31.39 vs 4.07, 48.05 vs 9.97; Homebrew/brew 34.59 vs 3.72, 54.61 vs 8.61; ruby/ruby 152.94 vs 22.81, 283.86 vs 56.00. About 5.9x-9.3x parallel and 4.3x-6.3x single-process (ratios derived from page data). |
| **Workload** | Lint five pinned repositories (Rails, RuboCop, Mastodon, Homebrew, Ruby; 1,765-7,464 files each) with the default configuration and JSON output, checking complete inspection and offense fields on every timed run; 393 shared cops. |
| **Metric** | wall time per full lint run, s (fastest of two alternating runs) |
| **Hardware** | AMD EPYC 7763 (GitHub Actions runner, 4 logical CPUs) |
| **OS** | Linux (x86_64-pc-linux, runner image 20261012.334.1) |
| **Toolchain** | Ruby 4.0.8 with YJIT, RuboCop 1.92.1, Sonicop revision 4408950 |
| **Measured** | 2026-10-22 |
| **Last commit** | 2026-10-31 |
| **Platforms** | Native executables for Linux, macOS and Windows via platform gems |
| **Install** | gem install sonicop |
| **Links** | [repository](https://github.com/owayo/sonicop) · [benchmark](https://github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15fd41/README.md) |

## Verdict

On five large Ruby codebases in a dedicated GitHub Actions run, Sonicop finished parallel runs in 3.7-23 s where RuboCop took 31-153 s, about 5.9x-9.3x faster, and single-process runs 4.3x-6.3x faster (derived from page data), with offense counts within about 1% of RuboCop's. The authors caution that RuboCop 1.92.1 runs slightly different cops than the 1.89 set Sonicop matches, so these are not strict equivalent-work ratios; all 609 RuboCop 1.89 cop names are implemented and default-config reports match offense by offense on RuboCop's own tree, Rails and Mastodon.

**Why tier A:** Recorded CI run with hardware (AMD EPYC 7763, 4 logical CPUs), Ruby, RuboCop and Sonicop revisions, pinned corpus commits, raw JSON results and a make target to reproduce; first-party.

## Use it when

- RuboCop runs dominate CI or pre-commit time on a large Ruby codebase
- You use default or standard .rubocop.yml configurations without custom Ruby extensions

## Skip it when

- You rely on custom RuboCop extensions, which need the optional Ruby runtime path
- You need RuboCop's server, LSP or MCP modes

## How it is fast

Runs as a native executable with no Ruby process start-up, parses with tree-sitter-ruby, and inspects files in parallel; system CPU time drops from seconds to well under one.

## What it costs

- A reimplementation that must track RuboCop releases cop by cop

## Problems with the evidence

- RuboCop 1.92.1 ran different cops than Sonicop's 1.89 conformance target, so the authors decline to call these equivalent-work ratios
- Ruby corpus has parser and cop differences and autocorrect is not yet idempotent on it
- 4-CPU CI runner; no warm-cache timings

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured on 2026-10-22 in a [dedicated GitHub Actions run](https://github.com/owayo/sonicop/actions/runs/39778331289) with Ruby 4.0.8 (`RUBYOPT=--yjit`), RuboCop 1.92.1 and Sonicop revision `4408950`. Hardware: AMD EPYC 7763 64-Core Processor (4 logical CPUs), x86_64-pc-linux, runner image `20261012.334.1`.
>
> — [github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15f…](https://github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15fd41/README.md)

> | rails/rails | `62b5458` | 3,551 | 167,889 | 167,760 | 65.37 / 65.52 | 11.04 / 11.10 | 114.81 / 115.10 | 26.60 / 26.81 | | rubocop/rubocop | `f009b33` | 1,765 | 5,501 | 5,766 | 34.98 / 35.04 | 3.81 / 3.82 | 57.54 / 57.54 | 9.37 / 9.39 | | mastodon/mastodon | `fad3685` | 3,290 | 15,292 | 15,286 | 31.39 / 31.50 | 4.07 / 4.10 | 48.05 / 48.18 | 9.97 / 10.02 | | Homebrew/brew | `38ee325` | 2,179 | 49,…
>
> — [github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15f…](https://github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15fd41/README.md)

> The newer reference performs different work, as the offense counts show. These times do not establish equivalent-work speed ratios or improvement over a previous Sonicop build.
>
> — [github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15f…](https://github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15fd41/README.md)

> **All 609 RuboCop 1.89 cop names are implemented**
>
> — [github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15f…](https://github.com/owayo/sonicop/blob/8479d67b62cbdb017c748e972d58bb53ea15fd41/README.md)

</details>
