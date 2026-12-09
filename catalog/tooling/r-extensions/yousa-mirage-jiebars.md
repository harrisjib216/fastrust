# jiebaRS (Chinese word segmentation for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> jiebaR replacement on the jieba-rs crate: 8x to 11x faster segmentation of whole texts and up to 25x on batched sentences, but slower than jiebaR when tagging many short strings one call at a time.

| | |
|---|---|
| **Beats** | jiebaR 0.11, the standard CRAN package for Chinese segmentation (C++ port of jieba) |
| **Claimed result** | Medians in ms, jiebaR vs jiebaRS per-string vs batch. Fortress Besieged segmentation, whole text 43.0 vs 3.8 vs 3.9; sentences (8,849) 154.3 vs 54.2 vs 6.1 (25.1x batch). Dream of the Red Chamber POS tagging on sentences (16,095): 419.3 vs 471.9 vs 74.6 (0.9x per string, 5.6x batch); keywords on paragraphs (2,654): 250.2 vs 312.7 vs 17.8 (0.8x, 14.1x). Summary: segmentation 7.8–11.1x and tagging 6.2–8.4x on a whole text; batch 5.3–25.1x; per string down to 0.7x |
| **Workload** | Segmentation, POS tagging and keyword extraction over the full texts of Fortress Besieged (246,625 characters) and Dream of the Red Chamber (855,342 characters), fed as one string, as paragraphs or as sentences |
| **Metric** | median wall time (bench::mark, min_time 1 s) |
| **Hardware** | Apple M5, 10 cores |
| **OS** | macOS Golden Gate 27.2.1 |
| **Toolchain** | R 4.6.2, jiebaRS 0.4.0 (jieba-rs 0.11, extendr-api 0.9), jiebaR 0.11 |
| **Measured** | 2026-11-28 |
| **Last commit** | 2026-12-06 |
| **Platforms** | CRAN source package; binaries from CRAN and r-universe |
| **Install** | install.packages("jiebaRS") |
| **Links** | [repository](https://github.com/Yousa-Mirage/jiebaRS) · [documentation](https://yousa-mirage.github.io/jiebaRS/) · [benchmark](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md) |

## Verdict

The README's own table supports its claims within their stated limits: on a whole novel jiebaRS segments 7.8–11.1x and tags 6.2–8.4x faster than jiebaR, keyword extraction is 3.5–4.1x faster, and batch calls on paragraph or sentence vectors are 5.3–25.1x faster. The authors also publish where it loses: called once per string, POS tagging on 16,095 sentences takes 471.9 ms vs jiebaR's 419.3 ms and keyword extraction on 2,654 paragraphs 312.7 vs 250.2 ms (down to 0.7x). Much of the whole-text and batch gain comes from rayon parallelism on a 10-core machine; output differs slightly (segmentation-boundary F1 0.941–0.968 against jiebaR).

**Why tier A:** First-party, but the bench::mark script, raw results CSV and an environment file (Apple M5, 10 cores, R 4.6.2, package versions, date) are in the repository; the two novel texts must be supplied separately.

## Use it when

- Segmenting or tagging large Chinese corpora in R, especially as one vectorized call
- You want jiebaR-style results with a maintained, faster backend

## Skip it when

- Your code calls the tagger or keyword extractor once per short string in a loop; the per-call cost can make it slower than jiebaR
- You need token-for-token identical output to an existing jiebaR pipeline: HMM-based unknown-word handling differs

## How it is fast

jiebaRS calls messense's jieba-rs segmenter, splits a long text at boundaries where segmentation cannot change and processes the pieces in parallel with rayon, and accepts a whole character vector so a batch is one FFI crossing spread across cores. jiebaR runs its C++ cppjieba engine single-threaded and has no batch API, so each string is a separate call.

## What it costs

- Different HMM unknown-word results from jiebaR
- Parallel by default, which competes with other parallel work in the R session

## Problems with the evidence

- Single machine (10-core Apple M5); whole-text and batch gains depend on core count
- Per-string POS tagging and keyword extraction were 0.7x–0.9x of jiebaR in several rows
- Segmentation differs slightly from jiebaR (boundary F1 0.941–0.968), mostly from unknown-word recognition

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> jiebaR has no batch API, so it is called once per string; jiebaRS is timed both that way and as one batch call.
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Fortress Besieged | Segmentation | Whole text (1) | 43.0 | 3.8 | 3.9 | 11.3x | 11.1x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Fortress Besieged | Segmentation | Sentences (8,849) | 154.3 | 54.2 | 6.1 | 2.9x | 25.1x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Dream of the Red Chamber | POS tagging | Sentences (16,095) | 419.3 | 471.9 | 74.6 | 0.9x | 5.6x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Dream of the Red Chamber | Keywords | Paragraphs (2,654) | 250.2 | 312.7 | 17.8 | 0.8x | 14.1x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> On a single long text, jiebaRS automatically splits it where the result cannot change and processes the pieces in parallel: segmentation is 7.8–11.1x and tagging 6.2–8.4x faster than jiebaR. Keyword extraction needs the whole text and is not split; it is 3.5–4.1x faster. On many strings, a batch call runs in parallel and is 5.3–25.1x faster.
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> but tagging and keyword extraction have a higher fixed cost per call and can be slower than jiebaR on many very short inputs (down to 0.7x).
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Fortress Besieged | 246,625 | 128,985 | 128,849 | 0.11% | 18,375 | 18,793 | 0.929 | 0.968 |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> | Dream of the Red Chamber | 855,342 | 451,792 | 451,109 | 0.15% | 44,634 | 45,595 | 0.865 | 0.941 |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> Test environment: Apple M5, macOS Golden Gate 27.2.1, R version 4.6.2 (2026-10-29), jiebaRS 0.4.0, jiebaR 0.11.
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README_en.md)

> "cores","10"
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/tools/bench/environment.csv)

> "date","2026-11-28"
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/tools/bench/environment.csv)

> jieba-rs = { version = "0.11", features = ["textrank", "tfidf"] }
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/src/rust/Cargo.toml)

</details>
