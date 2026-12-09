# editdistpy (Levenshtein and Damerau-OSA distance for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3) since 0.4.0; Cython/C++ before` · `MIT` · 🟢 active

> Edit-distance library for Python (used by symspellpy) whose published 2.3-3.1x lead over editdistance predates its 2026 Rust rewrite and has not been re-measured.

| | |
|---|---|
| **Beats** | editdistance (roy-ht/editdistance, a C++ Levenshtein extension) |
| **Claimed result** | README (Python 3.8.12, 2,000,000 iterations): Levenshtein 0.3030 vs editdistance 0.7036 usec/pass on completely different single words, 0.3772 vs 1.1646 on a short sentence, 1.1531 vs 2.8700 on a long sentence; about 2.3x, 3.1x and 2.5x (derived from page data) |
| **Workload** | Distance between fixed string pairs (single words, a short sentence, a ~75-character sentence) repeated 2,000,000 times, editdistpy Levenshtein and Damerau-OSA vs editdistance. |
| **Metric** | microseconds per call |
| **Toolchain** | Python 3.8.12, Cython/C++ editdistpy (pre-0.4.0) |
| **Measured** | 2021-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Python 3.11+ wheels |
| **Install** | pip install editdistpy |
| **Links** | [repository](https://github.com/mammothb/editdistpy) · [documentation](https://pypi.org/project/editdistpy/) · [benchmark](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md) |

## Verdict

The README's benchmark, 2.3x-3.1x faster than editdistance, was run on Python 3.8.12 in 2021 against the old Cython/C++ editdistpy. The core was rewritten in Rust with bit-parallel Myers/Hyyrö algorithms in 0.4.0 (July 2026) and no numbers for the Rust version have been published.

**Why tier D:** The only numbers measure a previous, non-Rust implementation on a Python version the package no longer supports; they say nothing measured about the current code.

## Use it when

- You compute many short-string distances with a max_distance cutoff, as symspellpy does
- You need Damerau optimal string alignment, which editdistance does not provide

## Skip it when

- You need current numbers before switching: none have been published for the Rust core
- You already use RapidFuzz, which covers the same metrics with its own published benchmarks

## How it is fast

Since 0.4.0 the distances are computed in Rust with bit-parallel Myers/Hyyrö algorithms, which process up to 64 cells of the dynamic-programming matrix per machine word, plus an early cutoff when max_distance is set.

## What it costs

- Native wheels only
- Narrow API: Levenshtein and Damerau-OSA distances only

## Problems with the evidence

- The benchmark is from November 2021 on Python 3.8.12, which the package dropped in 0.1.6
- It measured the Cython/C++ implementation replaced by Rust in 0.4.0
- No hardware stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> A simple benchmark was done on Python 3.8.12 against [editdistance](https://github.com/roy-ht/editdistance) which implements the Levenshtein edit distance
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

> single_dif string         test_damerau_osa               0.3055 usec/pass 611.02 msec total 2000000 iterations         test_levenshtein               0.3030 usec/pass 606.05 msec total 2000000 iterations         test_editdistance              0.7036 usec/pass 1407.27 msec total 2000000 iterations
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

>         test_levenshtein               0.3772 usec/pass 754.42 msec total 2000000 iterations
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

>         test_editdistance              1.1646 usec/pass 2329.30 msec total 2000000 iterations
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

>         test_levenshtein               1.1531 usec/pass 2306.22 msec total 2000000 iterations
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

>         test_editdistance              2.8700 usec/pass 5740.06 msec total 2000000 iterations
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/README.md)

> v0.4.0 (2026-07-12) ------------------- - Rewrite core from Cython/C++ to Rust. - Replace DP algorithm with bit-parallel Myers/Hyyro algorithms
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/CHANGELOG.md)

> v0.1.6 (2025-06-07) ------------------- - Drop Python 3.8 support
>
> — [github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7…](https://github.com/mammothb/editdistpy/blob/7a5ef34f447f60c5a9f5885dd4833c7d6c116d62/CHANGELOG.md)

</details>
