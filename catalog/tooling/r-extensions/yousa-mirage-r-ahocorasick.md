# ahocorasick (multi-pattern string matching for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> BurntSushi's aho-corasick for R: 10-188x faster than stringr loops at counting matches of 32-2,000 patterns, though a stringr loop wins at detect-only.

| | |
|---|---|
| **Beats** | Looping over patterns with base R (gregexpr/grepl, fixed = TRUE) or stringr (stringr 1.6.0); also AhoCorasickTrie and polars |
| **Claimed result** | Median ms, Apple M5, R 4.6.2. Count, 500 English docs × 2,000 dictionary patterns: ahocorasick 13.40, polars native 14.80, stringr 2522.01, base 3125.35. Count, 500 English docs × 32 common patterns: 4.407 vs stringr 44.67 vs base 64.49. Count, 3 long English texts: 7.968 vs stringr 77.86 vs base 4194.92. Detect only, long English texts: ahocorasick 0.0775 vs stringr 0.0116 |
| **Workload** | Detect, count and extract occurrences of 32-2,000 patterns across English, Chinese and mixed documents (20,000 short, 500 medium, or 3-4 novel-length texts), each method returning an R object; bench::mark with min_time 1 s. |
| **Metric** | median wall time (bench::mark) |
| **Hardware** | Apple M5 |
| **OS** | macOS (aarch64-apple-darwin23) |
| **Toolchain** | R 4.6.2; ahocorasick 0.3.0, stringr 1.6.0, polars 2.1.0, AhoCorasickTrie 0.1.4, bench 1.1.4 |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-12-06 |
| **Platforms** | CRAN package; binaries from CRAN, P3M and r-universe |
| **Install** | install.packages("ahocorasick") |
| **Links** | [repository](https://github.com/Yousa-Mirage/r-ahocorasick) · [documentation](https://yousa-mirage.github.io/r-ahocorasick/) · [benchmark](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv) |

## Verdict

The published CSVs back the README: for counting and extracting matches into R objects, ahocorasick is fastest in every case among the R-vector methods, from about 10x faster than stringr on short pattern lists (4.41 vs 44.68 ms) to 188x on a 2,000-word dictionary (13.40 vs 2,522 ms) and 526x faster than base R on long English texts (derived from page data). The README also says where it doesn't win, and the data agree: for detect-only, stringr's short-circuiting loop is faster when common patterns match almost every document (0.0116 vs 0.0776 ms), and polars' native string functions, kept inside polars, come close (up to 1.4x slower, and marginally faster in one case).

**Why tier A:** First-party, but the bench::mark scripts, raw result CSVs and an environment file (Apple M5, R 4.6.2, package versions, date) are in the repository; the Chinese test corpora are also committed.

## Use it when

- Counting or extracting hundreds or thousands of fixed keywords across a corpus in R
- Chinese or mixed-script text, which AhoCorasickTrie (ASCII only) can't handle

## Skip it when

- You only need to know whether any common pattern appears, where a short-circuiting stringr or base loop was faster
- Your data already lives in polars, whose native string functions came within 1.4x of it

## How it is fast

All patterns are compiled once into one Aho-Corasick automaton in Rust and each document is scanned a single time, with UTF-8 handled natively. Base R and stringr have no multi-pattern search, so code loops over patterns and rescans every document once per pattern, which grows with the dictionary size.

## What it costs

- Fixed strings only, not regular expressions
- A compiled package (binaries on CRAN and r-universe; a Rust toolchain to build from source)

## Problems with the evidence

- First-party, one Apple M5 machine
- Detect-only results favour simple loops when matches are common

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> For counting and extracting matches from R character vectors, `ahocorasick` was the fastest method in every case, and many times faster than base R or stringr loops over the patterns. For only detecting whether documents match, a simple loop can be faster when common patterns match nearly every document.
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/README.md)

> "date","2026-11-27" "r_version","R version 4.6.2 (2026-10-29)"
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/environment.csv)

> "cpu","Apple M5"
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/environment.csv)

> "package_stringr","1.6.0"
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/environment.csv)

> "en_medium_dict","en_medium","en_dict_2000",500,5000,2.38418579101562,2000
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/cases.csv)

> "en_medium_dict","ahocorasick","count",13.4042529971339
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_dict","polars_native","count",14.8024760128465
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_dict","base","count",3125.35521600512
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_dict","stringr","count",2522.01180298289
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_common","ahocorasick","count",4.40762301150244
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_common","base","count",64.4934919982916
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_medium_common","stringr","count",44.6792580041802
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_long_common","ahocorasick","count",7.96859599358868
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_long_common","base","count",4194.92365101178
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_long_common","stringr","count",77.8692910098471
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_long_common","ahocorasick","detect",0.077572010923177
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

> "en_long_common","stringr","detect",0.011603013263084
>
> — [github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e78936176…](https://github.com/Yousa-Mirage/r-ahocorasick/blob/b4fe2aba1f9c461e789361768afa233f7086331c/bench/results/comparison.csv)

</details>
