# flashtext2 (keyword extraction and replacement, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟡 stale

> A Rust rewrite of the flashtext keyword extractor; claims 2.5-3x faster extraction and about 10x faster replacement, with numbers only in charts.

| | |
|---|---|
| **Beats** | flashtext, the pure-Python keyword trie library it rewrites (and regular expressions) |
| **Claimed result** | approximately 3-10x faster than the original version; extracting keywords is usually 2.5-3x faster, and replacing them is about 10x, on a 10k-word (60k-character) sentence |
| **Workload** | Extract and replace 0-100,000 random keywords in a 10,000-word random sentence (about 60,000 characters), flashtext vs flashtext2. |
| **Metric** | time |
| **Last commit** | 2024-07-04 |
| **Platforms** | abi3 CPython 3.8+ wheels |
| **Install** | pip install flashtext2 |
| **Links** | [repository](https://github.com/shner-elmo/flashtext2) · [documentation](https://pypi.org/project/flashtext2/) · [benchmark](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/README.md) |

## Verdict

The README gives two different headlines for the same comparison, 'approximately 3-10x faster than the original' and, in its performance section, 'usually 2.5-3x' for extraction and 'about 10x' for replacement. The only data behind either is in two chart images, and the 'orders of magnitude faster than regular expressions' claim has no numbers. A directional 2.5-3x extraction and about 10x replacement gain over flashtext is plausible but unverifiable from text.

**Why tier D:** Directional first-party figures whose data is only in PNG charts; the benchmark scripts are public, but no hardware, versions or raw results are.

## Use it when

- You extract or replace many fixed keywords in large texts and already use flashtext
- You need non-Latin text handled (Unicode word boundaries and case folding)

## Skip it when

- You need byte-for-byte flashtext output: tokenization differs (UAX #29 instead of [A-Za-z0-9_]+), so matches can change
- You want a maintained dependency: the last release was in July 2024

## How it is fast

Keywords live in a Rust trie and the text is tokenized and matched in one native pass (with Unicode word segmentation and case folding), instead of flashtext's character-by-character trie walk in Python.

## What it costs

- Different tokenization from flashtext
- A compiled dependency

## Problems with the evidence

- The README's two headlines disagree (3-10x vs 2.5-3x for extraction)
- Results are only in chart images with no hardware or versions
- No numbers support the comparison with regular expressions

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Its orders of magnitude faster compared to regular expressions.
>
> — [github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e7…](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/README.md)

> - **Rewritten for Better Performance**: Completely rewritten in Rust, making it approximately 3-10x faster than the original version.
>
> — [github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e7…](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/README.md)

> Extracting keywords is usually 2.5-3x faster, and replacing them is about 10x.
>
> — [github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e7…](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/README.md)

> The words have on average 6 characters, and a sentence has 10k words, so the length is 60k.
>
> — [github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e7…](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/README.md)

> words = random.sample(all_words, 10_000)
>
> — [github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e7…](https://github.com/shner-elmo/flashtext2/blob/0f4e1db7176874af40bf9395ed6e753f8a1fca4d/benchmarks/benchmark_extract.py)

</details>
