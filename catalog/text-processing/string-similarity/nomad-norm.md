# norm (fzf v1/v2 ports)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust ports of fzf's v1 and v2 matching algorithms; 3.9x to 9.3x faster than fuzzy-matcher in its author's benchmark, but level with nucleo on a real completion list.

| | |
|---|---|
| **Beats** | fuzzy-matcher 0.3 SkimMatcherV2 with smart case (also compared: nucleo-matcher from a December 2023 fork) |
| **Claimed result** | norm fzf-v2 vs fuzzy-matcher skim-v2: emacs list 6.74 vs 26.53 ms (3.94x), needle 'e' 6.81 vs 62.99 ms (9.25x), 5-character needle in 200 characters 0.62 vs 4.48 µs (7.23x), in 501 characters 1.58 vs 9.31 µs (5.89x). Against nucleo-matcher: 7.43 ms (1.10), 6.74 ms (0.99), 0.98 µs (1.58), 3.02 µs (1.91); against the C telescope-fzf-native: 9.10 ms on the emacs list (1.35). The greedy fzf-v1 port: 5.15 ms, 3.20 ms, 0.26 µs, 0.10 µs |
| **Workload** | Scoring one needle against every entry of a 95,655-item Emacs completion list (needles 'emacs' and 'e'), and against single 200- and 501-character strings with the needle in the middle; score only, no match ranges. |
| **Metric** | time per pass (criterion) |
| **Hardware** | 2018 MacBook Pro, 2.2 GHz 6-core Intel Core i7 |
| **Measured** | 2023-12-02 |
| **Last commit** | 2024-05-27 |
| **Platforms** | Any Rust target; no SIMD intrinsics beyond memchr |
| **Install** | cargo add norm --features fzf-v2 |
| **Links** | [repository](https://github.com/nomad/norm) · [documentation](https://docs.rs/norm) · [benchmark](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md) |

## Verdict

In its author's benchmark norm's port of fzf's default v2 algorithm is 3.9x to 9.3x faster than fuzzy-matcher's skim matcher, but against nucleo, the matcher most new code would pick instead, it is level on the realistic Emacs completion list (6.74 vs 7.43 ms, and 6.81 vs 6.74 ms with a one-letter needle) and ahead only on single long strings. The crate has had no release since December 2023 or commit since May 2024, and frizbee has since reported about 4x over nucleo, so the README's goal of the fastest implementation is not what the data shows today.

**Why tier C:** The benchmark repository (criterion) and machine are public, but it was written and run by norm's author, states no rustc version, and dates from December 2023.

## Use it when

- You want fzf's exact scoring (v1 or v2, including its query syntax) in Rust and already use fuzzy-matcher, which it beat by 3.9x or more

## Skip it when

- You are choosing a fuzzy matcher today: nucleo was level with it on the Emacs list and is maintained by the Helix project, and frizbee reports about 4x over nucleo
- You need a maintained dependency: no release since 0.1.1 in December 2023

## How it is fast

The fzf-v2 port keeps fzf's Smith-Waterman scoring but first checks with memchr that the needle's characters occur in order and narrows the haystack to the window between the first and last possible match, so only that slice is scored; one-character needles take a separate fast path. The fzf-v1 port is fzf's greedy forward-then-backward scan, which runs in linear time without a score matrix and is much faster but does not always find the best-scoring alignment.

## What it costs

- Only the two fzf algorithms; no multithreading, picker or Unicode grapheme handling like nucleo's
- Unmaintained since 2024

## Problems with the evidence

- Written and run by norm's author on a 2018 laptop; no rustc version stated
- Nucleo was benchmarked from the author's own fork with a single-character-needle fix, not a released version
- The relative column compares everything to norm-fzf-v2; the faster fzf-v1 numbers are for a greedy algorithm that can return a worse match, so they are not like-for-like
- Two of the four benchmarks score a single string, where per-call setup dominates; the Emacs list is the realistic case

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Performance is a top priority for this crate. Our goal is to have the fastest implementation of every metric algorithm we provide, across all languages.
>
> — [github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe…](https://github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe/README.md)

> - `FzfV2`: port of the algorithm used by fzf when launching without any extra   flags or with `--algo=v2`;
>
> — [github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe…](https://github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe/README.md)

> All the benchmarks were run on a 2018 MacBook Pro with a 2.2 GHz 6-Core i7.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `emacs`: matches the word `"emacs"` against a list of 95655 possible   haystacks with a median length of 37 characters.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-clangd`  | 34.24     | 5.08     | | `fuzzy-matcher-skim-v2` | 26.53     | 3.94     | | `norm-fzf-v1`           | 5.15      | 0.76     | | `norm-fzf-v2`           | 6.74      | 1        | | `nucleo-matcher`        | 7.43      | 1.10     | | `sublime_fuzzy`         | 242.8     | 36.02    | | `telescope-fzf-native`  | 9.10      | 1.35     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-clangd`  | 86.48     | 12.7     | | `fuzzy-matcher-skim-v2` | 62.99     | 9.25     | | `norm-fzf-v1`           | 3.20      | 0.47     | | `norm-fzf-v2`           | 6.81      | 1        | | `nucleo-matcher`        | 6.74      | 0.99     | | `sublime_fuzzy`         | 170.82    | 25.08    | | `telescope-fzf-native`  | 15.05     | 2.21     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-clangd`  | 9.12      | 14.71    | | `fuzzy-matcher-skim-v2` | 4.48      | 7.23     | | `norm-fzf-v1`           | 0.26      | 0.42     | | `norm-fzf-v2`           | 0.62      | 1        | | `nucleo-matcher`        | 0.98      | 1.58     | | `sublime_fuzzy`         | 16.55     | 26.69    | | `telescope-fzf-native`  | 1.34      | 2.16     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> | `fuzzy-matcher-clangd`  | 21.49     | 13.6     | | `fuzzy-matcher-skim-v2` | 9.31      | 5.89     | | `norm-fzf-v1`           | 0.10      | 0.06     | | `norm-fzf-v2`           | 1.58      | 1        | | `nucleo-matcher`        | 3.02      | 1.91     | | `sublime_fuzzy`         | 105.32    | 66.66    | | `telescope-fzf-native`  | 3.40      | 2.15     |
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `medium-middle` matches a needle of length 5 that occurs in the middle of a   haystack of length 200;
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> `long-middle` matches a needle of length 5 that occurs in the middle of a   haystack of length 501;
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/README.md)

> matcher: SkimMatcherV2::default().smart_case(),
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/src/fuzzy_matcher.rs)

> fuzzy-matcher = "0.3"
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/Cargo.toml)

> # Contains a bug fix that hasn't yet been merged into master.
>
> — [github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e…](https://github.com/noib3/fuzzy-benches/blob/efc3e8d9a50a274e68e3097140c751e6cc5a8fe3/Cargo.toml)

> version = "0.1.1"
>
> — [github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe…](https://github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe/Cargo.toml)

> license = "MIT"
>
> — [github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe…](https://github.com/nomad/norm/blob/bebd2b5d9987317f29cffc7487ba2aaf25307abe/Cargo.toml)

> it outperforms [Nucleo](https://github.com/helix-editor/nucleo) by ~4x
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

</details>
