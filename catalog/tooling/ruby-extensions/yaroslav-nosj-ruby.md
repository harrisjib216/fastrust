# nosj (json-gem-compatible JSON parser and generator for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (nosj crate; Ruby extension through magnus)` · `MIT` · 🟢 active

> A SIMD JSON parser/generator for Ruby that mirrors the json gem's API; 1.0-1.8x faster than the bundled json gem, more against Oj/Yajl, and up to 14x on Rails encoding.

| | |
|---|---|
| **Beats** | The json gem bundled with Ruby (json 2.21.1 on Ruby 4.0.6 + YJIT), plus Oj, RapidJSON, FastJsonparser and Yajl; ActiveSupport's own JSON encoder for Rails mode |
| **Claimed result** | README: '1.0–1.8× faster than the bundled json gem, 1.3–11× faster than Oj'. Parse, times slower than nosj: json ×1.03 (citm_catalog) to ×1.79 (tolstoy), Oj ×1.47 to ×8.28 (canada); generate: json ×0.98 (canada, a tie) to ×1.30 (tolstoy). Rails mode vs ActiveSupport: ×1.7 (100-record index) to ×14.2 (HTML-heavy content). NOSJ.dig_file ×5.2 vs read + parse + dig |
| **Workload** | benchmark-ips over the standard JSON corpus (twitter, citm_catalog, canada, gsoc-2018, mesh, numbers and others): parse each file to Ruby objects and generate it back; separately, ActiveSupport::JSON.encode on Rails-shaped payloads and file APIs on twitter.json. |
| **Metric** | throughput |
| **Hardware** | AWS EC2 c7a.2xlarge (AMD EPYC 9R14, Zen 4); Rails and file-API tables on an Apple Silicon dev box |
| **OS** | Linux (EC2); macOS for the Rails and file tables |
| **Toolchain** | Ruby 4.0.6 + YJIT; json 2.21.1, Oj 3.17.4, RapidJSON 0.4.0, FastJsonparser 0.6.0, Yajl 1.4.3; nosj PGO build |
| **Measured** | 2026-07-16 |
| **Last commit** | 2026-10-24 |
| **Platforms** | CRuby 3.3+; precompiled platform gems for Linux, macOS (Apple Silicon) and Windows x64, otherwise built with Rust |
| **Install** | gem "nosj", require: "nosj/json" (reroutes JSON.parse/generate), or require: "nosj/rails" for the ActiveSupport encoder |
| **Links** | [repository](https://github.com/yaroslav/nosj-ruby) · [documentation](https://rubygems.org/gems/nosj) · [benchmark](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md) |

## Verdict

The README's own headline is modest and its tables bear it out: against the bundled json gem, parsing is 1.03x to 1.79x faster across 13 standard documents and generation 0.98x (a tie on canada.json) to 1.30x, while Oj is 1.47x to 8.28x slower than nosj on parse. The large multiples are elsewhere: the Rails encoder is 1.7x to 14.2x faster than ActiveSupport's, and the partial-read file APIs are about 5x faster than read + parse + dig.

**Why tier A:** First-party, but the harness and corpus are in the repository and the README states the EC2 instance and CPU, Ruby and every competing gem's version, the PGO build and the date.

## Use it when

- Rails apps that spend real time in render json: or ActiveSupport::JSON.encode, especially with user-generated HTML in strings
- You still use Oj or Yajl and want a faster engine with json-gem semantics
- You only need a few fields out of large JSON files (dig_file, lazy documents)

## Skip it when

- Plain JSON.parse/generate on a current json gem is not a profile hotspot: the gain there is 0-80%
- You rely on json options nosj doesn't implement (create_additions, object_class, decimal_class and others), which fall back to the json gem through the drop-in

## How it is fast

The Rust nosj crate parses with NEON/SSE2/AVX2 kernels and emits events instead of a tree, and the extension builds Ruby strings, interned hash keys and containers directly on the Ruby heap during the parse, so nothing is materialised twice. Generation walks Ruby objects once with fused scan-and-escape kernels, and builds are profile-guided on the benchmark corpus. In Rails the win is larger because ActiveSupport's encoder escapes and recurses through as_json in Ruby.

## What it costs

- A native extension with SIMD paths per platform, in place of a default gem
- json 3.0 strictness by default (duplicate keys, invalid UTF-8 and lone surrogates are errors)

## Problems with the evidence

- First-party benchmark; the json gem itself has become much faster in recent releases, which is why the gap to it is now small
- Rails-mode and file-API tables were measured on an unnamed Apple Silicon dev box, not the EC2 machine
- Numbers are from a PGO build; precompiled gems are PGO-trained on the same corpus the benchmark uses

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> 1.0–1.8× faster than the bundled json gem, 1.3–11× faster than Oj, and up to 17× faster than Yajl
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> Every installed JSON gem, benchmark-ips: AWS EC2 c7a.2xlarge (AMD EPYC 9R14, Zen 4), Ruby 4.0.6 + YJIT, json 2.21.1, Oj 3.17.4, RapidJSON 0.4.0, FastJsonparser 0.6.0, Yajl 1.4.3, PGO build, 2026-07-16. `×N` = times slower than nosj.
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | canada | **248** | ×1.10 | ×8.28 | ×1.45 | ×1.51 | ×4.96 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | citm_catalog | **504** | ×1.03 | ×1.97 | ×2.07 | ×1.83 | ×4.93 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | gsoc-2018 | **397** | ×1.30 | ×1.47 | ×1.81 | ×1.80 | ×4.78 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | tolstoy | **8.9k** | ×1.79 | ×1.96 | ×2.29 | ×2.10 | ×17.31 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | canada | **150** | ×0.98\* | ×10.98 | ×11.20 | ×10.87 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | tolstoy | **8.3k** | ×1.30 | ×4.15 | ×6.50 | ×14.54 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> \* canada-generate is a statistical tie with the json gem (within measurement error).
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | `NOSJ.dig_file` (one deep field) | 246 | ×5.2 vs read + parse + dig |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> stock ActiveSupport (Apple Silicon dev box, Ruby 4.0.6 + YJIT, activesupport 8.1, medians of 5 interleaved per-process rounds, outputs verified byte-identical first, 2026-07-17;
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

> | 100-record index (with timestamps) | 33.7k | ×1.7 | | HTML-heavy user content | 177.7k | ×14.2 |
>
> — [github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76…](https://github.com/yaroslav/nosj-ruby/blob/da65bba1e61db0833131fd60b5c5fd76c323d10f/README.md)

</details>
