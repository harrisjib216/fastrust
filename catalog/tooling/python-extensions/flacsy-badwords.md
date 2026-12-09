# BadWords (Rust profanity filter for Python, PyPI: badwords-py)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust profanity filter for Python that checks short texts in microseconds, hundreds of times faster than glin-profanity.

| | |
|---|---|
| **Beats** | glin-profanity 3.3.0 (pure Python), rule-based mode |
| **Claimed result** | Clean text (43 chars) 10.3 µs vs 4316 µs; bad word 3.0 µs vs 886 µs; censor 3.1 µs vs 1401 µs; 5 texts 17.8 µs vs 9798 µs; roughly 300–550× |
| **Workload** | is_profane, censor and a 5-text batch on short English/Russian strings |
| **Metric** | mean µs per call over 50,000 iterations (BadWords) and 1,000 (glin-profanity) |
| **Hardware** | Intel Core i7-10700KF @ 3.80GHz (8C/16T), 32 GB DDR4 3200MHz |
| **OS** | Ubuntu 24.04.2 LTS |
| **Toolchain** | glin-profanity 3.3.0; release builds |
| **Last commit** | 2026-09-04 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install badwords-py |
| **Links** | [repository](https://github.com/FlacSy/badwords) · [documentation](https://pypi.org/project/badwords-py/) · [benchmark](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/README.md) |

## Verdict

The committed scripts/bench_compare.py runs both libraries on the same texts with English and Russian loaded and each library's default options. Results: clean 43-character text 10.3 µs vs 4316 µs, a bad word 3.0 µs vs 886 µs, censor 3.1 µs vs 1401 µs, 300-550x overall. These are the numbers for that one baseline. glin-profanity is slow (milliseconds per short text), the more widely used Python filters such as better-profanity were not measured, and the README does not show that the two default configurations do the same normalization work. The README's 'what a Rust core buys against a pure-Python one' generalizes from a single library.

**Why tier A:** Public comparison script, named CPU, RAM and OS, baseline version, and criterion and pytest-benchmark tables for the library itself; first-party.

## Use it when

- You filter chat or user content in Python at high volume
- You use glin-profanity's rule-based mode

## Skip it when

- You need a comparison against better-profanity or profanity-check (not measured)

## How it is fast

Word lists are compiled into Rust matchers; text is normalized and scanned in one pass, stopping at the first hit, with the GIL released for batches.

## What it costs

- Fuzzy matching (match_threshold) is much slower than exact matching

## Problems with the evidence

- Single, slow pure-Python baseline
- Default options of each library; equivalence of normalization not shown

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Clean text (43 chars) | 10.3 µs | 4316 µs | | Bad word (8 chars) | 3.0 µs | 886 µs | | Censor | 3.1 µs | 1401 µs | | 5 texts | 17.8 µs (one batch call) | 9798 µs (five calls) |
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/README.md)

> Roughly 300–550×, which is what a Rust core buys against a pure-Python one.
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/README.md)

> | Intel® Core™ i7-10700KF @ 3.80GHz (8C/16T) | 32 GB DDR4 3200MHz | Ubuntu 24.04.2 LTS |
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/README.md)

> | Scenario | BadWords | glin-profanity 3.3.0 |
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/README.md)

>     glin = Filter({"languages": ["english", "russian"]})
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/scripts/bench_compare.py)

>     n_bw, n_glin = 50_000, 1_000  # glin ~500x slower
>
> — [github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e…](https://github.com/FlacSy/badwords/blob/48e2827b6ff77177a6b353e94ca3999f39e4a82c/scripts/bench_compare.py)

</details>
