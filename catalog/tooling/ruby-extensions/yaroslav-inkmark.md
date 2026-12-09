# Inkmark (pulldown-cmark Markdown renderer for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (pulldown-cmark; Ruby extension through magnus)` · `MIT` · 🟢 active

> A CommonMark/GFM Markdown gem for Ruby on pulldown-cmark; matches or beats redcarpet (up to 1.29x) and is 3-9x faster than commonmarker and markly in its own feature-parity benchmark.

| | |
|---|---|
| **Beats** | redcarpet (C extension, the usual fast Ruby Markdown gem) and kramdown (pure Ruby), plus markly, commonmarker and rdiscount |
| **Claimed result** | README: 'Up to 1.3× faster than redcarpet', 'about 3×–9× faster than other Ruby Markdown gems with native extensions'. i/s on EC2 c7a.large, Ruby 4.0.2 + YJIT: commonmark-spec (201.3 KB) inkmark 1,172, redcarpet 908 (1.29x slower), kramdown 26 (45.08x slower); commonmarker-readme inkmark 16,658, redcarpet 12,988 (1.28x), kramdown 113 (147.42x); large-4k inkmark 64,051, redcarpet 58,420 (1.10x); medium-1k redcarpet 216,968, inkmark 213,478 (1.02x slower); tiny-256b redcarpet 535,972, inkmark 511,019 (1.05x slower) |
| **Workload** | Markdown to HTML on eight real documents from a 0.3 KB snippet to the 201 KB CommonMark spec, each gem configured for CommonMark + core GFM (tables, strikethrough, task lists, footnotes, tagfilter) without typographics, autolinks, highlighting or heading ids; benchmark-ips through rake benchmark. |
| **Metric** | throughput |
| **Hardware** | AWS EC2 c7a.large (AMD EPYC) |
| **OS** | Linux |
| **Toolchain** | Ruby 4.0.2 with YJIT; pulldown-cmark 0.13 with its simd feature, via magnus 0.9 |
| **Measured** | 2026-04-22 |
| **Last commit** | 2026-10-24 |
| **Platforms** | CRuby 3.3+; precompiled gems, no toolchain needed |
| **Install** | gem 'inkmark' (Inkmark.to_html(markdown)) |
| **Links** | [repository](https://github.com/yaroslav/inkmark) · [documentation](https://rubygems.org/gems/inkmark) · [benchmark](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md) |

## Verdict

The headline is stated carefully and the eight-input table matches it: Inkmark beats redcarpet by 1.10x to 1.29x on documents of 3.7 KB and up, the two are within 5% on inputs of 1 KB and under (redcarpet is ahead on two of them), and every other gem is 2.6x to 147x slower. Since redcarpet is not CommonMark-conformant, Inkmark gives redcarpet-class speed with conformance.

**Why tier A:** First-party, but the harness and vendored inputs are in the repository and the README names the EC2 instance type, the Ruby version and YJIT, and tunes every gem to the same feature set.

## Use it when

- You want redcarpet-level speed with CommonMark/GFM conformance
- You render many Markdown documents server-side (comments, docs, LLM output) and kramdown or commonmarker shows in profiles

## Skip it when

- You depend on redcarpet's custom renderer classes or kramdown's extended syntax
- Inputs are tiny snippets where redcarpet is as fast or slightly faster

## How it is fast

pulldown-cmark is a pull parser that streams events straight into an HTML writer with no AST, and its simd feature speeds up scanning for special characters. Inkmark caches its default options and runs Ruby handlers inside that single pass, so a plain render is one native call; commonmarker and markly build a node tree first, and kramdown does everything in Ruby.

## What it costs

- Young gem (0.3.x), so the API may still change
- Native extension in place of a pure-Ruby or long-established C gem

## Problems with the evidence

- First-party benchmark on one EC2 instance size; competing gem versions are not listed in the README
- The 'other native gems' are 2.6x-9.3x slower, a slightly wider range than the README's 'about 3×–9×' (derived from page data)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Up to 1.3× faster than redcarpet _(not CommonMark-conformant)_, about 3×–9× faster than other Ruby Markdown gems with native extensions.
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> Numbers below are from AWS EC2 `c7a.large` (AMD EPYC), Ruby 4.0.2 with YJIT on.
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> Measuring apples to apples: every adapter is tuned for **feature parity** with Inkmark's defaults
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> inkmark:        1,172 i/s redcarpet:        908 i/s -  1.29x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> kramdown:          26 i/s - 45.08x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> inkmark:       16,658 i/s redcarpet:     12,988 i/s -   1.28x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> kramdown:         113 i/s - 147.42x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> inkmark:       64,051 i/s redcarpet:     58,420 i/s -   1.10x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> redcarpet:    216,968 i/s inkmark:      213,478 i/s -  1.02x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> redcarpet:    535,972 i/s inkmark:      511,019 i/s -   1.05x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> | `tiny-256b` | 0.3 KB | 3-line CommonMark snippet—parser setup/overhead-bound |
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> | `commonmark-spec` | 201.3 KB | CommonMark spec—code-block-heavy, edge-case-heavy |
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

</details>
