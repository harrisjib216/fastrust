# ruMorph (Russian morphological analyzer in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT AND CC-BY-SA-4.0` · 🟢 active

> Rust Russian morphology analyzer for Python, 6-8x faster than pymorphy3[fast] at parsing and lemmatization and more accurate on UD test sets.

| | |
|---|---|
| **Beats** | pymorphy3 2.0.6, with and without the pymorphy3[fast] C++ DAWG extension; mystem 3.1 |
| **Claimed result** | Thousands per second, ruMorph vs pymorphy3 vs pymorphy3[fast]: parse 654 / 20 / 104; lemmatize 1 296 / 22 / 169; inflect 1 425 / 76 / 76; agree 1 367 / 85 / 84. Text: 619 682 tokens/s vs 24 226 (pymorphy3) and 81 863 (mystem). README: 6-8x parse/lemmatize, 16-19x inflection |
| **Workload** | Morphological analysis, lemmatization and inflection of Russian word forms from the UD SynTagRus test set |
| **Metric** | Thousands of operations per second (single thread); tokens per second |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS 26 |
| **Toolchain** | Python 3.11; pymorphy3 2.0.6, mystem 3.1 via pymystem3 0.2.0 |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install rumorph |
| **Links** | [repository](https://github.com/sergeyshk/rumorph) · [documentation](https://sergeyshk.github.io/ruMorph/) · [benchmark](https://sergeyshk.github.io/ruMorph/performance/) |

## Verdict

The README's 6-8x for parsing and lemmatization is measured against the fast C++-backed pymorphy3, not plain pymorphy3: 654 vs 104 thousand parses/s and 1,296 vs 169 thousand lemmatizations/s, single-threaded on 128,251 SynTagRus word forms; inflection and agreement are 1,425 vs 76 and 1,367 vs 84 (16-19x). Whole-text parsing reaches 619,682 tokens/s against pymorphy3's 24,226 and mystem's 81,863. The comparison script pins every package in a lockfile, and ruMorph is also more accurate on the UD test sets, so the speed is not bought with worse output. Some operation rows were measured on ruMorph 0.5.0 and are stated to be within noise of 0.8.0.

**Why tier A:** First-party, but with a public comparison script and lockfile, Apple M3 Pro and every system's version stated.

## Use it when

- Lemmatizing or tagging Russian text in Python where pymorphy2/3 is the bottleneck
- You want UD-style tags directly comparable with spaCy or Stanza output

## Skip it when

- You depend on pymorphy's OpenCorpora grammeme API unchanged: ruMorph's API differs

## How it is fast

The OpenCorpora/Wiktionary dictionary is compiled into a compact Rust structure loaded in 7 ms and shared between analyzers; lists of words are analysed without the GIL so threads scale.

## What it costs

- Different API and tag set from pymorphy (migration guide provided)

## Problems with the evidence

- Some operation timings are from ruMorph 0.5.0
- Pre-1.0 API may change

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Разбор и лемматизация в 6-8 раз быстрее, чем в pymorphy3 с ускорением `pymorphy3[fast]`, форма по признакам и согласование с количеством - в 16-19 раз
>
> — [github.com/sergeyshk/rumorph/blob/7a8d02148872495858445fb7f82cabebf…](https://github.com/sergeyshk/rumorph/blob/7a8d02148872495858445fb7f82cabebf2929848/README.md)

> Разбор словоформы: analyze в цикле, parse   654   20   104
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> Лемматизация: lemmatize , parse(word)[0].normal_form   1 296   22   169
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> Форма по признакам: inflect(Case="Gen") , inflect({"gent"})   1 425   76   76
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> Согласование с количеством: agree(5) , make_agree_with_number(5)   1 367   85   84
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> ruMorph   619 682
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> mystem   81 863
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> pymorphy3   24 226
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> Компьютер - Apple M3 Pro, macOS 26.
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> pymorphy3 2.0.6 со словарем pymorphy3-dicts-ru
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

> Операции - ruMorph 0.5.0 (в 0.6.0-0.8.0 - в пределах разброса замеров)
>
> — [sergeyshk.github.io/ruMorph/performance/](https://sergeyshk.github.io/ruMorph/performance/)

</details>
