# SpellKit (SymSpell spell checker for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Ruby extension)` · `MIT` · 🟢 active

> SymSpell spell checking for Ruby in Rust; its own fair re-run shows 7.3x Aspell on suggestion batches and 1.7x per word, not the 40x its headline still claims.

| | |
|---|---|
| **Beats** | GNU Aspell through the ffi-aspell gem (en_US dictionary) |
| **Claimed result** | README headline: '**40x faster** than Aspell for generating suggestions', '**3.7x faster**' for correctness checks. Detailed run, M4 Max, Ruby 3.3.0, 80k dictionary: suggestions for 13 misspelled words 3,162 vs 433 i/s ('7.3x faster'); correct? on 26 words 263,279 vs 72,099 i/s ('3.65x faster'); 10,000 single-word suggestions p50 63 vs 105 μs, p99 98 vs 182 μs ('1.7x faster at p50') |
| **Workload** | benchmark-ips: SpellKit.suggestions(word, 5) vs Aspell's suggestions for 13 misspelled words, correct? on 26 words, and a latency loop of 10,000 single-word suggestions. |
| **Metric** | throughput |
| **Hardware** | Apple M4 Max MacBook Pro |
| **OS** | macOS |
| **Toolchain** | Ruby 3.3.0; SymSpell 80k-word dictionary, edit distance 2; ffi-aspell with en_US |
| **Measured** | 2025-09-27 |
| **Last commit** | 2026-09-08 |
| **Platforms** | CRuby; no Aspell or Hunspell system packages needed |
| **Install** | gem 'spellkit' (then SpellKit.load!(dictionary: ...)) |
| **Links** | [repository](https://github.com/scientist-labs/spellkit) · [documentation](https://rubygems.org/gems/spellkit) · [benchmark](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md) |

## Verdict

The README's headline says SpellKit is '40x faster than Aspell for generating suggestions', but a September 2025 commit titled 'Making the benchmark more fair' removed the detailed section that figure came from, and the comparison added in its place measures 7.3x for a batch of 13 misspellings (3,162 vs 433 i/s) and 1.7x at the median for single-word suggestions (63 vs 105 µs). The 40x and the '< 25µs' p99 headline are left over from the earlier benchmark; the 80k-dictionary run gives p99 98 µs. The correctness-check figure (3.65x, headline 3.7x) holds.

**Why tier C:** First-party; the benchmark-ips script is in the repository and the machine and Ruby version are named, but results are summarised rather than shown as raw output.

## Use it when

- High-volume typo correction (search queries, user input) where a dictionary lookup per token adds up
- You want protected terms and skip patterns (URLs, code, product names) handled before correction

## Skip it when

- You need Aspell's phonetic suggestions for natural-language prose
- Single-word latency already matters little: the measured gap per word is 1.7x

## How it is fast

SymSpell precomputes deletion variants of every dictionary word, so a lookup generates the input's deletes and finds candidates by hash lookups instead of scoring phonetic and edit-distance neighbours the way Aspell does. The index is held in Rust and queried without leaving native code.

## What it costs

- SymSpell's precomputed deletes make the dictionary index large in memory
- Suggestions are edit-distance based, without Aspell's sound-alike matching

## Problems with the evidence

- Headline figures (40x, p99 < 25µs, 350,000+ ops/s) predate the revised benchmark and contradict the README's own detailed results
- First-party, one machine; Aspell uses its own en_US dictionary while SpellKit uses an 80k-word SymSpell list

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **3.7x faster** than Aspell for correctness checks - **40x faster** than Aspell for generating suggestions - **p99 latency < 25µs** even under load
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md)

> SpellKit vs Aspell (M4 Max MacBook Pro, Ruby 3.3.0, 80k dictionary):
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md)

> **Suggestion Performance (13 misspelled words):** - SpellKit: 3,162 i/s (316μs per batch) - Aspell: 433 i/s (2.31ms per batch) - **SpellKit is 7.3x faster**
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md)

> **Spell Checking (correct? on 26 words):** - SpellKit: 263,279 i/s (3.8μs per batch) - Aspell: 72,099 i/s (13.9μs per batch) - **SpellKit is 3.65x faster**
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md)

> **Latency Distribution (10,000 single-word suggestions):** - SpellKit: p50=63μs, p95=69μs, p99=98μs - Aspell: p50=105μs, p95=121μs, p99=182μs - **SpellKit is 1.7x faster at p50, 1.75x faster at p95**
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/README.md)

> - SpellKit: **40x faster** than Aspell
>
> — [github.com/scientist-labs/spellkit/blob/1777ed7c872a60135041947c34b…](https://github.com/scientist-labs/spellkit/blob/1777ed7c872a60135041947c34b6b6ddfb9ccf71/README.md)

> ### Comparison with Aspell (M1 MacBook Pro, Ruby 3.3.0)
>
> — [github.com/scientist-labs/spellkit/blob/1777ed7c872a60135041947c34b…](https://github.com/scientist-labs/spellkit/blob/1777ed7c872a60135041947c34b6b6ddfb9ccf71/README.md)

> aspell = FFI::Aspell::Speller.new("en_US")
>
> — [github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6…](https://github.com/scientist-labs/spellkit/blob/c56ce94536a16847dc9101213a6c26ff55936615/benchmark/comparison_aspell.rb)

</details>
