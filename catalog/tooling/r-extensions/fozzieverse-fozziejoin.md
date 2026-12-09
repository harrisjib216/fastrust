# fozziejoin (fuzzy joins for R data frames)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust fuzzy joins for R modelled on fuzzyjoin: 4-400x faster string-distance joins and about 100x faster difference joins on CI, but no gain on interval joins.

| | |
|---|---|
| **Beats** | fuzzyjoin, the standard CRAN package for inexact data-frame joins (stringdist_join, difference_join, distance_join, interval_join) |
| **Claimed result** | Raw nanosecond rows include OSA at 5,034,250 comparisons fozzie 36007577 vs fuzzy 2042191197, Jaro-Winkler fozzie 1332586249 vs fuzzy 12155582158, Jaccard at 15,102,750 comparisons fozzie 44273299 vs fuzzy 17899090294. Medians of 10 runs (derived from page data): string joins Jaccard 279-403x, Levenshtein 44-66x, OSA 29-49x, Hamming 58-86x, cosine 33-35x, q-gram 20x, Jaro-Winkler 9.5-11x, LCS 4.2-7.0x, Damerau-Levenshtein 4.2-6.3x, Soundex 2.4-3.1x, difference joins 100-173x, distance joins 23-73x and interval joins 1.0-1.4x |
| **Workload** | Inner joins of 250-750 sampled misspellings against the qdapDictionaries word list for ten string distances (max distance 1, or 0.5 for similarity measures), plus numeric difference, Euclidean distance and interval joins at 1e6-1e8 pairwise comparisons; microbenchmark, 10-15 runs each. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (CPU not recorded) |
| **OS** | Linux |
| **Toolchain** | R and Rust stable from the CI setup actions; fozziejoin 0.0.x vs current CRAN fuzzyjoin |
| **Measured** | 2026-04-14 |
| **Last commit** | 2026-11-03 |
| **Platforms** | CRAN package (R); rayon parallelism, largest gains on Linux per the README |
| **Install** | install.packages("fozziejoin") |
| **Links** | [repository](https://github.com/fozzieverse/fozziejoin) · [documentation](https://CRAN.R-project.org/package=fozziejoin) · [benchmark](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv) |

## Verdict

The raw microbenchmark CSVs support 'significant, especially for string distance joins': taking the median of 10 runs, fozziejoin's string joins of misspellings against a 20,000-word dictionary are 4.2-7.0x faster than fuzzyjoin for Damerau-Levenshtein and LCS, 29-86x for OSA, Levenshtein and Hamming, and 279-403x for Jaccard; numeric difference joins are 100-173x and distance joins 23-73x faster (derived from page data). Interval joins show essentially no gain (1.0-1.4x), which the README doesn't mention. fozziejoin runs in parallel with rayon on the CI runner while fuzzyjoin is single-threaded, and the results are checked for equality with fuzzyjoin except Soundex.

**Why tier C:** First-party; scripts, a GitHub Actions workflow and raw per-run CSVs are in the repository, but the runner's CPU and core count are not recorded and the README shows results only as a chart.

## Use it when

- Fuzzy string matching of names, addresses or misspellings between data frames, especially with Jaccard, Levenshtein, OSA or Hamming distance
- Numeric difference or distance joins over millions of candidate pairs

## Skip it when

- Interval joins, where it matched fuzzyjoin's speed
- You depend on fuzzyjoin's exact semantics: NA handling and the Jaro-Winkler prefix parameter differ

## How it is fast

fuzzyjoin builds candidate pairs in R and scores them with stringdist or vectorised arithmetic, materialising large intermediate data frames. fozziejoin computes the distances in Rust over the cross product in parallel with rayon and returns only the matching pairs; interval joins gain little because fuzzyjoin already delegates them to IRanges' compiled interval trees.

## What it costs

- A pre-1.0 package (0.0.17) with a few documented behaviour differences from fuzzyjoin

## Problems with the evidence

- Medians computed here from the raw CSVs; the README shows only a chart
- fozziejoin uses all runner cores via rayon while fuzzyjoin runs single-threaded
- CI runner hardware is not recorded

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Performance improvements relative to `fuzzyjoin` can be significant, especially for string distance joins.
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/README.md)

> Linux users will observe the largest performance gains, presumably due to the relative efficiency of parallelization via `rayon`.
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/README.md)

> "fozzie",36007577,"osa",5034250,"Linux" "fuzzy",2042191197,"osa",5034250,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv)

> "fozzie",1332586249,"jw",5034250,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv)

> "fuzzy",12155582158,"jw",5034250,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv)

> "fozzie",44273299,"jaccard",15102750,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv)

> "fuzzy",17899090294,"jaccard",15102750,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_string_benchmark.csv)

> "fuzzy",226431640,"difference",1e+06,"Linux" "fozzie",1797367,"difference",1e+06,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_difference_benchmark.csv)

> "fozzie",368883898,"interval",1e+08,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_interval_benchmark.csv)

> "fuzzy",502765112,"interval",1e+08,"Linux"
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/results/rbase_interval_benchmark.csv)

> runs-on: ubuntu-latest
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/.github/workflows/run_rbase_benches.yml)

> if (!isTRUE(all.equal(fuzzy, fozzie)) && p$method != "soundex") {
>
> — [github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4…](https://github.com/fozzieverse/fozziejoin/blob/d70b6f42701e3a779931b2893ae4678cea1116de/benchmarks/string_benchmark.R)

</details>
