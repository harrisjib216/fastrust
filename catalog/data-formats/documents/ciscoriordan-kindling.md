# Kindling (Kindle MOBI/AZW3 builder, kindlegen replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust replacement for Amazon's deprecated kindlegen; its ~7,000x dictionary speedup comes from not building kindlegen's inflection index, while books and comics build about 30-40x faster.

| | |
|---|---|
| **Beats** | Amazon's kindlegen (deprecated in 2020, now only inside Kindle Previewer 3), run under Rosetta 2 on Apple Silicon for the dictionary case; KCC (Kindle Comic Converter, Python) for comics |
| **Claimed result** | Greek dictionary (80K headwords, 452K entries): kindlegen 12+ hours with frequent OOM vs 6 seconds (~7,000x); Divine Comedy with 138 illustrations (29MB of images): 19 seconds vs 0.5 seconds (~40x); Pepper & Carrot comic (20 images): 1.4 seconds vs 0.05 seconds (~30x). Against KCC, a 200-page comic: ~30 seconds vs ~3 seconds. |
| **Workload** | Building a Kindle dictionary from a Greek lexicon with inflected forms, an illustrated EPUB book, and comics (20 and 200 pages) into Kindle MOBI/AZW3. |
| **Metric** | build time |
| **OS** | macOS on Apple Silicon implied for the dictionary run (kindlegen under Rosetta 2); otherwise not stated |
| **Last commit** | 2026-12-02 |
| **Platforms** | Prebuilt binaries for macOS (Apple Silicon and Intel), Linux x86_64 and Windows x86_64 |
| **Install** | cargo install kindling-mobi, or a release binary |
| **Links** | [repository](https://github.com/ciscoriordan/kindling) · [documentation](https://docs.rs/kindling-mobi) · [benchmark](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md) |

## Verdict

The ~7,000x dictionary figure is a 6-second build against a kindlegen run reported as '12+ hours, frequent OOM', and the README attributes it to skipping kindlegen's inflection index and to Rosetta 2 emulation: Kindling writes no separate inflection index, so the two tools don't produce the same structure. The book and comic rows (about 40x and 30x) are more like-for-like, but none of the rows give a machine, kindlegen version or repeat count.

**Why tier C:** First-party README table with rounded timings and no hardware, versions, method or benchmark script; the 12+ hour baseline is a reported range, not a measurement.

## Use it when

- You build Kindle dictionaries, especially for heavily inflected languages, where kindlegen takes hours or runs out of memory
- You need headless, scriptable MOBI/AZW3 builds in CI now that kindlegen is deprecated

## Skip it when

- You need byte-for-byte kindlegen output, including its separate inflection index
- You publish through Kindle Direct Publishing, which takes EPUB directly and needs no local MOBI build

## How it is fast

A native multi-threaded binary (image work through the image crate and rayon) instead of a 32-bit x86 kindlegen run under Rosetta 2. For dictionaries it indexes headwords and inflected forms in the orth index directly and writes no separate inflection index, avoiding the superlinear inflection-rule computation kindlegen performs.

## What it costs

- A reverse-engineered format writer: device compatibility is tested by the author, and huffdic compression is off by default because no Kindle has opened such a file yet
- Images are always re-encoded as JPEG

## Problems with the evidence

- The dictionary comparison isn't like-for-like: Kindling's dictionaries have no separate inflection index (header field 0xFFFFFFFF), which kindlegen spends most of its time building
- kindlegen's time includes Rosetta 2 emulation on Apple Silicon; no native x86 run is given
- Rounded timings with no hardware, versions or repeat counts

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | Greek dictionary (80K headwords, 452K entries) | 12+ hours, frequent OOM | 6 seconds | ~7,000x |
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> | Divine Comedy (138 illustrations, 29MB of images) | 19 seconds | 0.5 seconds | ~40x |
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> | Pepper & Carrot comic (20 images) | 1.4 seconds | 0.05 seconds | ~30x |
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> | Comic conversion (200 pages) | ~30 seconds | ~3 seconds |
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> The ~7,000x dictionary speedup comes from skipping *kindlegen*'s complex inflection index computation (which scales superlinearly) and avoiding Rosetta 2 overhead on Apple Silicon.
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> This means kindling writes **no separate inflection index**, and the inflection index field in the MOBI header (offset 28) is `0xFFFFFFFF`.
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> Amazon deprecated *kindlegen* in 2020, leaving no supported way to build Kindle MOBIs.
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> It is off by default because no Kindle has yet opened a huffdic file kindling wrote.
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

> | Image format | PNG/JPEG (PNG causes blank pages on Scribe) | JPEG only (safest for all Kindle devices) |
>
> — [github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fff…](https://github.com/ciscoriordan/kindling/blob/8d7d4713a0f2b389e139296874fffbd5422c53fd/README.md)

</details>
