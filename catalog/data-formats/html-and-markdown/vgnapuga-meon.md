# meon-md (meon flat parsing engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A declarative flat-parsing engine whose Markdown-subset parser reads input 3x-12x faster than pulldown-cmark, but is not CommonMark and builds no tree.

| | |
|---|---|
| **Beats** | pulldown-cmark 0.13.6 (event stream drained, no rendering, scalar build), with comrak 1.2.0 parsing to an AST as an upper bound |
| **Claimed result** | Stable build, small corpora, meon-md vs pulldown-cmark vs comrak: plain 2.8531 GiB/s vs 893.48 MiB/s vs 326.00 MiB/s; hot 990.79 MiB/s vs 137.62 MiB/s; heavy 811.59 MiB/s vs 115.46 MiB/s. Big corpora: hot 995.80 MiB/s vs 89.611 MiB/s; heavy 821.19 MiB/s vs 68.515 MiB/s. About 3x to 12x pulldown-cmark's input throughput (derived from page data) |
| **Workload** | Three synthetic Markdown corpora (plain prose, 'hot' light markup, 'heavy' dense markup) tiled past cache size, and a 'big' variant 100x larger; each parser is black_boxed in one warmed process. meon-md builds its flat span table; pulldown-cmark's event iterator is fully drained; comrak builds its AST. |
| **Metric** | throughput |
| **Toolchain** | Stable Rust (rust-version 1.86) and nightly-2026-05-22 with RUSTFLAGS="-C target-cpu=native" and meon's avx2 feature; pulldown-cmark and comrak without SIMD features |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any; optional AVX2/AVX-512 paths on x86-64 (AVX-512 untested) |
| **Install** | cargo add meon-md (the engine is the meon and meon-macros crates) |
| **Links** | [repository](https://github.com/vgnapuga/meon) · [documentation](https://docs.rs/meon-md) · [benchmark](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md) |

## Verdict

On the project's synthetic corpora meon-md consumes Markdown about 3x to 12x faster than pulldown-cmark and holds its throughput as input grows, but it is deliberately not CommonMark-compliant: it parses a subset into flat span vectors with no AST, reference-link resolution or rendering. The comparison is between different jobs, as its own documentation says, so it is not a drop-in speedup for a CommonMark parser.

**Why tier C:** First-party Criterion benchmarks with public code and commands (stable and a pinned nightly with target-cpu=native), but no CPU, OS or date stated, and corpora are synthetic tiled documents.

## Use it when

- You need to pull specific element kinds (headings, links, code spans) out of large amounts of Markdown and a subset grammar is acceptable
- Indexing or analysis pipelines that want flat span tables rather than rendered HTML

## Skip it when

- You need CommonMark or GFM conformance, reference links, or HTML rendering: use pulldown-cmark or comrak
- Untrusted input whose output must match what a standard Markdown renderer shows

## How it is fast

A macro-generated parser with no runtime dispatch writes zero-copy byte-offset spans into one vector per element kind (headings, links, bold and so on) instead of building a tree or emitting events, using SWAR or AVX2 scans for delimiters. The output stays a compact table of u32 pairs, so throughput barely drops when the document no longer fits in cache; single-kind extractors run at memchr speed over that kind's markers.

## What it costs

- No tree: nesting must be reconstructed from spans if you need it
- Grammar defined through the define_parser! macro DSL

## Problems with the evidence

- Different jobs: meon-md parses a Markdown subset with no AST, reference-link resolution or rendering, so the ratios are not like-for-like
- Synthetic, regular corpora; the project warns they do not establish a lower bound for production throughput
- No hardware or date stated
- The nightly AVX2 rows compare meon's SIMD path against pulldown-cmark and comrak built without their simd features
- The JSON grammar (meon-json) is a structural reader without validation or number parsing, and is still slower than sonic-rs on object-heavy corpora in the same documents

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> > CommonMark-compliant — it parses a Markdown subset into flat, type-indexed
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> | `plain` | [958.96 µs]=[2.8531 GiB/s] | [3.1357 ms]=[893.48 MiB/s] | [8.5942 ms]=[326.00 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> | `hot`   | [799.49 µs]=[990.79 MiB/s] | [5.7558 ms]=[137.62 MiB/s] | [12.526 ms]=[63.239 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> | `heavy` | [1.8508 ms]=[811.59 MiB/s] | [13.009 ms]=[115.46 MiB/s] | [31.617 ms]=[47.508 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> | `hot`   | [79.546 ms]=[995.80 MiB/s] | [883.96 ms]=[89.611 MiB/s] | [2.5298 s]=[31.312 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> | `heavy` | [182.91 ms]=[821.19 MiB/s] | [2.1923 s]=[68.515 MiB/s]  | [5.7502 s]=[26.122 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> > meon on AVX2; `pulldown-cmark` and `comrak` scalar (no `simd` feature).
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/MD_COMPARE.md)

> vectors for a Markdown *subset* (no AST, reference-link resolution, or
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/README.md)

> > **Synthetic data notice.** Regular generated corpora do not establish a
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/README.md)

> pulldown-cmark = { version = "0.13.6", default-features = false }
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/Cargo.toml)

> | `objects` | [500.93 ms]=[300.17 MiB/s] | [686.90 ms]=[218.90 MiB/s] | [675.94 ms]=[222.45 MiB/s] | [422.73 ms]=[355.69 MiB/s] |
>
> — [github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bd…](https://github.com/vgnapuga/meon/blob/985ec24da5d2b34f8762d88b98dc40b2395bde49/benches/JSON_COMPARE.md)

</details>
