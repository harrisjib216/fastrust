# Commonmarker (comrak Markdown renderer for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (comrak; Ruby extension through magnus and rb-sys)` · `MIT` · 🟢 active

> Ruby's most-downloaded Markdown gem, wrapping Rust's comrak; 5-38x faster than pure-Ruby kramdown, but slower than the C gems redcarpet and markly in an independent run.

| | |
|---|---|
| **Beats** | kramdown (pure Ruby, Jekyll's default) and the C-extension gems redcarpet and markly (cmark-gfm) |
| **Claimed result** | Commonmarker README, Ruby 3.4.0dev: Kramdown::Document#to_html 7.24x slower (3789-byte input), 6.63x slower (3051 bytes), 5.51x slower (11,064,832 bytes); Markly 2.42x-2.49x, 1.11x and 1.29x-1.34x slower. Inkmark's benchmark, Ruby 4.0.2 + YJIT on EC2 c7a.large, i/s: commonmark-spec redcarpet 908, markly 453, commonmarker 345, kramdown 26; commonmarker-readme redcarpet 12,988, commonmarker 4,268, markly 3,974, kramdown 113; small-512b redcarpet 368,401, markly 61,175, commonmarker 46,658, kramdown 3,952. Across Inkmark's eight inputs Commonmarker beats kramdown 12x-38x but trails redcarpet 2.6x-9.3x and trails markly on seven of eight (derived from page data) |
| **Workload** | Markdown to HTML through each gem's idiomatic call: Commonmarker's rake benchmark on three inputs (3.8 KB, 3 KB, an 11 MB concatenation of the Pro Git book); Inkmark's harness on eight real documents from 0.3 KB to 201 KB with every gem set to CommonMark + core GFM and no highlighting. |
| **Metric** | throughput |
| **Hardware** | Commonmarker: arm64-darwin24 (Apple Silicon, model not stated); Inkmark cross-check: AWS EC2 c7a.large (AMD EPYC) |
| **OS** | macOS; Linux (EC2) |
| **Toolchain** | Ruby 3.4.0dev (2024-12-25) for Commonmarker's run; Ruby 4.0.2 with YJIT for Inkmark's |
| **Measured** | 2024-12 |
| **Last commit** | 2026-11-30 |
| **Platforms** | CRuby 3.2 to 4.x; precompiled native gems for common platforms |
| **Install** | gem 'commonmarker' (Commonmarker.to_html(text, options: {...})) |
| **Links** | [repository](https://github.com/gjtorikian/commonmarker) · [documentation](https://rubygems.org/gems/commonmarker) · [benchmark](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md) |

## Verdict

Against pure-Ruby kramdown the gain is real: 5.51x to 7.24x in Commonmarker's own benchmark and 12x to 38x in Inkmark's (derived from page data). Against the C-extension gems that Rubyists usually reach for when speed matters it is not faster: Commonmarker's README shows it 1.11x to 2.49x ahead of Markly, but Inkmark's independent run with every gem set to the same GFM features has Markly ahead on most inputs and redcarpet 2.6x to 9.3x faster than Commonmarker (derived from page data).

**Why tier B:** Commonmarker's own numbers are first-party with only Ruby 3.4.0dev on arm64-darwin24 stated; Inkmark's maintainer, who ships a competing gem, publishes a feature-parity harness on a named EC2 instance with Ruby 4.0.2 + YJIT.

## Use it when

- You render Markdown with kramdown and want a CommonMark/GFM-conformant renderer that is several times faster
- You want comrak's extensions (footnotes, alerts, math, wikilinks, syntax highlighting) from Ruby

## Skip it when

- You already use redcarpet or markly and only need speed: they were faster in Inkmark's feature-parity run
- You need kramdown's syntax extensions (attribute lists, definition lists in kramdown style)

## How it is fast

All parsing and HTML rendering happens in comrak, a CommonMark/GFM parser in Rust, so the only Ruby work is one call in and one String out; kramdown builds its tree and renders it in Ruby. Building a Ruby-visible node tree (Commonmarker::Node) costs extra, which is why that path is about half the speed of to_html.

## What it costs

- A native extension built with Rust when no precompiled gem matches the platform
- Node API calls cross the Ruby/Rust boundary per node and are much slower than to_html

## Problems with the evidence

- Commonmarker's README benchmark is from a Ruby 3.4 prerelease in December 2024 and does not include redcarpet
- Inkmark's maintainer publishes a competing gem; the harness is public and tunes every gem to the same feature set
- Commonmarker 3.0 changed defaults to plain CommonMark with no extensions, so default output differs from the benchmarked configuration

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Ruby wrapper for Rust's [comrak](https://github.com/kivikakk/comrak) crate.
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> ruby 3.4.0dev (2024-12-25 master f450108330) +PRISM [arm64-darwin24]
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> Markly::Node#to_html:   112683.0 i/s - 2.42x  slower   Markly.render_html:   109848.3 i/s - 2.49x  slower Kramdown::Document#to_html:    37736.6 i/s - 7.24x  slower
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> Markly::Node#to_html:    31759.8 i/s - 1.11x  slower
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> Kramdown::Document#to_html:     5313.7 i/s - 6.63x  slower
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> Markly.render_html:       26.8 i/s - 1.29x  slower Markly::Node#to_html:       25.8 i/s - 1.34x  slower
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> Kramdown::Document#to_html:        6.3 i/s - 5.51x  slower
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> input size = 3789 bytes
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> input size = 3051 bytes
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> input size = 11064832 bytes
>
> — [github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c…](https://github.com/gjtorikian/commonmarker/blob/e100d78ac4914927d6c3974bf3c30bf9d04ce6ee/README.md)

> | `small-512b` | 0.5 KB | Short README section with headings and bullet lists |
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> Numbers below are from AWS EC2 `c7a.large` (AMD EPYC), Ruby 4.0.2 with YJIT on.
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> Measuring apples to apples: every adapter is tuned for **feature parity** with Inkmark's defaults—CommonMark + core GFM (tables, strikethrough, tasklists, footnotes, tagfilter), no typographics, no autolink, no syntax highlighting, no heading-id slugging.
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> redcarpet:        908 i/s -  1.29x slower markly:           453 i/s -  2.59x slower commonmarker:     345 i/s -  3.40x slower rdiscount:        212 i/s -  5.53x slower kramdown:          26 i/s - 45.08x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> redcarpet:     12,988 i/s -   1.28x slower commonmarker:   4,268 i/s -   3.90x slower markly:         3,974 i/s -   4.19x slower rdiscount:      2,676 i/s -   6.22x slower kramdown:         113 i/s - 147.42x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

> redcarpet:    368,401 i/s -  1.05x slower rdiscount:     74,032 i/s -  5.24x slower markly:        61,175 i/s -  6.35x slower commonmarker:  46,658 i/s -  8.32x slower kramdown:       3,952 i/s - 98.25x slower
>
> — [github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac…](https://github.com/yaroslav/inkmark/blob/e06bb7f8108b55a15c99c62ef57fb116ac108042/README.md)

</details>
