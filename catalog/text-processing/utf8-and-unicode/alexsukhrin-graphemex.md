# graphemex (Rust grapheme-cluster segmentation for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, unicode-segmentation, rayon)` · `MIT` · 🟡 stale

> Rust grapheme segmentation for Python: about 12-20x faster than the pure-Python grapheme package at splitting, with larger batch figures that use all cores.

| | |
|---|---|
| **Beats** | grapheme (pure-Python package) |
| **Claimed result** | Batch of 1000 texts (rayon) vs grapheme loop: grapheme_len mixed 6.440 ms vs 1465.842 ms (227.6x), split simple 65.897 vs 348.297 ms (5.3x), split emoji 19.7x; single calls: split simple text 0.291 vs 3.403 ms (11.7x), length mixed text 0.225 vs 14.178 ms (62.9x) |
| **Workload** | Splitting strings into grapheme clusters and counting them for ASCII, emoji and mixed-script texts, singly and in batches of 1,000 copies |
| **Metric** | mean of 100 runs |
| **Last commit** | 2025-06-11 |
| **Platforms** | CPython wheels |
| **Install** | pip install graphemex |
| **Links** | [repository](https://github.com/alexsukhrin/graphemex) · [documentation](https://pypi.org/project/graphemex/) · [benchmark](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md#performance) |

## Verdict

The 'up to 227.6x' batch figure times graphemex's batch functions, which spread the 1,000 texts across cores with rayon, against a single-threaded loop over the pure-Python grapheme package, and it is the counting case (grapheme_len) that returns one int per text. Splitting, which must build Python strings, is 5.3x-19.7x in the same batch tests, and single-call figures are 11.7x for split up to 62.9x for length. No hardware is stated, inputs are one repeated string per batch, and the C-backed regex module's \X, a common alternative, is not compared.

**Why tier C:** First-party; benchmark scripts are public but no machine, core count or versions are stated.

## Use it when

- Counting or truncating user-visible characters in many strings (UI limits, emoji-heavy text)

## Skip it when

- You already use the regex module's \X, a C implementation not compared here
- A few short strings per request

## How it is fast

Segmentation follows UAX #29 in Rust; length counting never creates Python strings, and batch functions process texts in parallel with rayon.

## What it costs

- Unmaintained since mid-2025

## Problems with the evidence

- Batch figures are multi-core against single-threaded Python
- No hardware stated; each batch repeats one string

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - Up to 227.6x faster for batch operations - Up to 62.9x faster for single operations
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> | Mean   | 6.440 ms          | 1465.842 ms       | 227.6x       |
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> | Mean   | 65.897 ms         | 348.297 ms        | 5.3x         |
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> | Mean   | 44.512 ms         | 878.896 ms        | 19.7x        |
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> | Mean   | 0.291 ms         | 3.403 ms          | 11.7x        |
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> | Mean   | 0.225 ms         | 14.178 ms         | 62.9x        |
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/README.md)

> texts.par_iter()
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/src/lib.rs)

> BATCH_SIZE = 1000 ITERATIONS = 100
>
> — [github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64…](https://github.com/alexsukhrin/graphemex/blob/0b03039ca99bbb4b110f8829b9e64da0ef4b69ac/examples/benchmark_batch_vs_grapheme.py)

</details>
