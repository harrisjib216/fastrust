# nucleo (fzf-style fuzzy matcher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> fzf-scoring fuzzy matcher from the Helix editor, measured 3x to 9x faster than skim's fuzzy-matcher in its own and an independent benchmark.

| | |
|---|---|
| **Beats** | fuzzy-matcher 0.3.7's SkimMatcherV2 (the matcher from skim, the common Rust choice for fzf-style matching before nucleo) |
| **Claimed result** | First-party, matching every path in the Linux kernel source: never_matches 2.30 vs 17.44 ms (7.6x), copying 2.12 vs 16.85 ms (7.9x), /doc/kernel 2.59 vs 18.32 ms (7.1x), //.h 9.53 vs 35.46 ms (3.7x). Independent fuzzy-benches, nucleo-matcher vs fuzzy-matcher-skim-v2: emacs (95,655 candidates) 7.43 vs 26.53 ms (3.6x), single-character needle 6.74 vs 62.99 ms (9.3x), 5-character needle in a 200-character string 0.98 vs 4.48 µs (4.6x), in a 501-character string 3.02 vs 9.31 µs (3.1x) (ratios derived from page data) |
| **Workload** | Scoring a fuzzy pattern against every candidate: all file paths of the Linux kernel source with four patterns (first-party, brunch), and in fuzzy-benches a 95,655-entry Emacs completion list with needles 'emacs' and 'e' plus single 200- and 501-character strings (criterion). Score only, no match indices. |
| **Metric** | time per pass over the candidate list (mean) |
| **Hardware** | Independent run: 2018 MacBook Pro, 2.2 GHz 6-core Intel Core i7; first-party run not stated |
| **Measured** | 2023-12-02 |
| **Last commit** | 2026-06-23 |
| **Platforms** | Any Rust target; no SIMD intrinsics (memchr is used for the prefilter) |
| **Install** | cargo add nucleo-matcher (or cargo add nucleo for the multithreaded picker) |
| **Links** | [repository](https://github.com/helix-editor/nucleo) · [documentation](https://docs.rs/nucleo-matcher) · [benchmark](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md) |

## Verdict

The README's 'around six times faster' than skim's fuzzy-matcher holds up: nucleo's own Linux-kernel path benchmark has it 7.1x to 8.0x faster on three patterns and 3.7x on the fourth, and an independent December 2023 run by the author of the norm crate found 3.1x to 9.3x across a real completion list and single-string tests. Both runs are from 2023, but fuzzy-matcher has not had a release since October 2020, so its side has not moved.

**Why tier B:** An independent benchmark (noib3/fuzzy-benches, criterion, code public, hardware stated) corroborates the first-party table. Its author maintains a competing crate, it used a nucleo fork with a bug fix, and neither run states a rustc version; the first-party table states no hardware.

## Use it when

- You are building a picker or completion UI that rescores thousands to millions of items on every keystroke
- You use fuzzy-matcher's SkimMatcherV2 and want fzf-compatible ranking that is several times faster
- Your candidates contain non-ASCII text: nucleo handles case folding and graphemes beyond ASCII, which skim's matcher does not

## Skip it when

- You need typo tolerance: nucleo, like fzf, only matches needles whose characters all appear in order
- You want the fastest option today: frizbee's own benchmarks put it about 4x ahead of nucleo on ASCII paths
- You need string distances (Levenshtein, Jaro) rather than fzf-style subsequence scoring; that is strsim or rapidfuzz territory

## How it is fast

nucleo keeps fzf's Smith-Waterman scoring but prefilters with memchr so candidates that cannot contain the needle in order are rejected before any scoring, uses a greedy O(N) matcher for very long matches, and avoids storing the full score matrices when only a score is needed. Candidates are converted once to a UTF-32 or ASCII form (Utf32String), so repeated matching as the user types does no Unicode segmentation. The high-level nucleo crate adds a lock-free item injector and parallel matching on a thread pool.

## What it costs

- MPL-2.0 licence (file-level copyleft), where fuzzy-matcher is MIT
- Items must be converted to Utf32String for the fastest path, which costs memory per item for non-ASCII text
- Few releases since early 2024; the matcher API is low-level and the high-level nucleo crate is tied to a tick-based, multithreaded design

## Problems with the evidence

- The README calls its benchmark 'more of a demonstration than a comprehensive benchmark suit'; the table dates from August 2023, before nucleo's first release, and states no hardware
- In the first-party benchmark nucleo is given haystacks already converted to its Utf32String form, while fuzzy-matcher gets &str each time
- The independent run used a nucleo-matcher fork with a single-character-needle fix and was written by the author of the competing norm crate; there norm's fzf-v2 port was on par with nucleo (6.74 vs 7.43 ms on the Emacs list)
- No rustc version for either run

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> **Compared to `skim`** (and the `fuzzy-matcher` crate) `nucleo` has an even larger performance advantage and is often around **six times faster** (see benchmarks below).
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/README.md)

> > WIP currently more of a demonstration than a comprehensive benchmark suit
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/README.md)

> Benchmark comparing the runtime of various patterns matched against all files in the source of the linux kernel.
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/README.md)

> nucleo "never_matches" |  2.30 ms  |2,493/2,500 skim "never_matches"   | 17.44 ms  |    574/574 nucleo "copying"       |  2.12 ms  |2,496/2,500 skim "copying"         | 16.85 ms  |    593/594 nucleo "/doc/kernel"   |  2.59 ms  |2,499/2,500 skim "/doc/kernel"     | 18.32 ms  |    546/546 nucleo "//.h"          |  9.53 ms  |1,049/1,049 skim "//.h"            | 35.46 ms  |    282/282
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/README.md)

> fuzzy-matcher = "0.3.7"
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/bench/Cargo.toml)

> let skim = fuzzy_matcher::skim::SkimMatcherV2::default();
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/bench/src/main.rs)

> nucleo.fuzzy_match(haystack.slice(..), Utf32Str::Ascii(needle.as_bytes())),
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/bench/src/main.rs)

> All the benchmarks were run on a 2018 MacBook Pro with a 2.2 GHz 6-Core i7.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `emacs`: matches the word `"emacs"` against a list of 95655 possible   haystacks with a median length of 37 characters.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-skim-v2` | 26.53     | 3.94     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `norm-fzf-v2`           | 6.74      | 1        | | `nucleo-matcher`        | 7.43      | 1.10     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-skim-v2` | 62.99     | 9.25     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `nucleo-matcher`        | 6.74      | 0.99     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-skim-v2` | 4.48      | 7.23     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `nucleo-matcher`        | 0.98      | 1.58     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-skim-v2` | 9.31      | 5.89     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `nucleo-matcher`        | 3.02      | 1.91     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `long-middle` matches a needle of length 5 that occurs in the middle of a   haystack of length 501;
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `medium-middle` matches a needle of length 5 that occurs in the middle of a   haystack of length 200;
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> # Contains a bug fix that hasn't yet been merged into master.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/Cargo.toml)

> license = "MPL-2.0"
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/Cargo.toml)

</details>
