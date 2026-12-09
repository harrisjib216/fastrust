# ahocorasick-rust (Aho-Corasick multi-pattern matching for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Ruby extension through magnus)` · `MIT` · 🟢 active

> Ruby wrapper for BurntSushi's aho-corasick; about 41x faster than an include? loop over 500 patterns, though its 27-67x headline is against a slow pure-Ruby gem.

| | |
|---|---|
| **Beats** | The pure-Ruby ahocorasick gem, and a naive patterns.select { \|p\| text.include?(p) } loop |
| **Claimed result** | README: 'Up to **67x faster** than pure Ruby implementations'. 500 patterns, 2,000 texts, real seconds. Setup 1 (avg 3,154 chars): each&include 6.791808, ruby_ahoc 4.547964, rust_ahoc 0.166964 (27.2x). Setup 2 (avg 49,162 chars): each&include 28.563194, ruby_ahoc 46.477702, rust_ahoc 0.686904 (67.7x). Against each&include: about 41x in both setups (derived from page data) |
| **Workload** | Find which of 500 random 3-10 letter patterns occur in each of 2,000 generated texts (filler words with embedded patterns), timed with Benchmark.bm; lookup returns the matched patterns. |
| **Metric** | time |
| **Toolchain** | Published for rahocorasick 0.1.1 (February 2023); current gem 2.4.0 on aho-corasick 1.1 via magnus 0.8 |
| **Measured** | 2023-02-19 |
| **Last commit** | 2026-10-30 |
| **Platforms** | CRuby 3.4+; precompiled gems for macOS and Linux (x86_64, ARM64) |
| **Install** | gem 'ahocorasick-rust' (then AhoCorasickRust.new(patterns).lookup(text)) |
| **Links** | [repository](https://github.com/jetpks/ahocorasick-rust-ruby) · [documentation](https://rubygems.org/gems/ahocorasick-rust) · [benchmark](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md) |

## Verdict

The 27.2x and 67.7x figures check out against their own output (4.548 vs 0.167 s, 46.478 vs 0.687 s), but they are measured against the pure-Ruby ahocorasick gem, which is slower than a plain include? loop on the larger texts (46.5 s vs 28.6 s). Against the simple include? loop, the more natural Ruby default, the gain is about 41x in both setups (derived from page data). The numbers are also not this gem's own: they were published in February 2023 for the original rahocorasick 0.1.1 and carried into this fork's README, and the current benchmark script generates different text lengths, so it does not reproduce them.

**Why tier C:** First-party raw Benchmark.bm output, but with no hardware, OS or Ruby version, measured on the 2023 predecessor gem, and the shipped script no longer matches the published setup.

## Use it when

- Matching hundreds or thousands of fixed keywords against many or long texts (content filtering, keyword tagging)
- You need overlapping matches, positions or replace_all over a large dictionary

## Skip it when

- You only test a few patterns, where String#include? or a Regexp.union is simpler
- You need regular expressions rather than fixed strings

## How it is fast

The patterns are compiled once into an Aho-Corasick automaton in Rust, and each text is scanned once for all of them. A Ruby include? loop scans the text once per pattern (500 passes), and the pure-Ruby ahocorasick gem walks its automaton one character at a time in the interpreter.

## What it costs

- A native dependency (precompiled for common platforms)
- Matches are byte-oriented fixed strings; case-insensitive mode is ASCII only

## Problems with the evidence

- The numbers were published in February 2023 for jinshuju's rahocorasick 0.1.1 and copied into this fork
- The headline compares against the pure-Ruby ahocorasick gem, which was slower than a naive include? loop on large texts
- No hardware or Ruby version, and scripts/benchmark.rb now uses text lengths of 500-25,000 and 1,000-10,500,000 characters, not the published averages

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Up to **67x faster** than pure Ruby implementations
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> - Words: 500 patterns - Test cases: 2,000 - Text length: 3,154 chars (avg), 23,676 (max)
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> each&include  6.487059   0.185424   6.672483 (  6.791808) ruby_ahoc     4.178672   0.138610   4.317282 (  4.547964) rust_ahoc     0.157662   0.004847   0.162509 (  0.166964)
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> > 🎈 **27.2x faster** than pure Ruby implementation!
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> - Text length: 49,162 chars (avg), 10,392,056 (max)
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> each&include 27.903179   0.237389  28.140568 ( 28.563194) ruby_ahoc    45.220535   0.363107  45.583642 ( 46.477702) rust_ahoc     0.670583   0.007192   0.677775 (  0.686904)
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> > 🎈 **67.7x faster** than pure Ruby implementation!
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/README.md)

> > 🎈 Rust version about 67.7x fast than Ruby (pure version).
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/54cdefad3c98879c814c32…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/54cdefad3c98879c814c32798dbab6b29c559867/README.md)

> Bug reports and pull requests are welcome on GitHub at https://github.com/jinshuju/rahocorasick.
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/54cdefad3c98879c814c32…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/54cdefad3c98879c814c32798dbab6b29c559867/README.md)

> text_length_range: (500..25_000)
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/scripts/benchmark.rb)

> patterns.select { |pattern| text.include?(pattern) }
>
> — [github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17…](https://github.com/jetpks/ahocorasick-rust-ruby/blob/ed0bfaff5b9fb00814da17a1d9e078737966d5f7/scripts/benchmark.rb)

</details>
