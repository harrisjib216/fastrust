# flashtext2 (keyword extraction and replacement, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟡 stale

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

The README gives two different headlines for the same comparison, 'approximately 3-10x faster than the original' and, in its performance section, 'usually 2.5-3x' for extraction and 'about 10x' for replacement. The only data behind either is in two chart images, and the 'orders of magnitude faster than regular expressions' claim has no numbers. The 2.5-3x extraction gain over flashtext matches one competitor's text timings (2.6x to 2.9x); the about 10x replacement gain remains unverifiable from text.

**Why tier B:** Independent but thin. flashtext2's own figures are directional and only in PNG charts with no hardware, versions or raw results. The competing TurboText project published text timings of flashtext2 against FlashText for keyword extraction that match the README's 2.5-3x, but it too omits hardware, versions and input size, and does not time replacement.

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
- The author of the competing TurboText keyword library timed exact keyword extraction in 2026 with 100 to 20,000 terms: flashtext2 took 1.1 ms against 2.9 to 3.2 ms for FlashText, 2.6x to 2.9x faster (derived from page data), in line with the README's 2.5-3x, while pyahocorasick took 0.4 to 0.7 ms; the text size, hardware and library versions are not given and replacement was not timed.

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-10</summary>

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

> | Library | 100 terms | 1,000 terms | 5,000 terms | 20,000 terms | Boundary-aware |
>
> — [github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a1…](https://github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a15501f95edb236/README.md)

> | FlashText | 2.9 ms | 3.0 ms | 3.1 ms | 3.2 ms | ✅ |
>
> — [github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a1…](https://github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a15501f95edb236/README.md)

> | flashtext2 | 1.1 ms | 1.1 ms | 1.1 ms | 1.1 ms | ✅ |
>
> — [github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a1…](https://github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a15501f95edb236/README.md)

> | pyahocorasick | 0.4 ms | 0.6 ms | 0.6 ms | 0.7 ms | ❌ |
>
> — [github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a1…](https://github.com/nishankmahore/TurboText/blob/fd469a2f2b28401869b27b0c5a15501f95edb236/README.md)

</details>
