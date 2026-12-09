# simdphrase (AVX-512 phrase search, against Meilisearch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `MIT` · 🟡 stale

> AVX-512 phrase-search index answering many phrase queries in microseconds; its '1600x faster than Meilisearch' discounts Meilisearch's time and compares different result sets.

| | |
|---|---|
| **Beats** | Meilisearch 1.11.3 phrase search over the same MS MARCO corpus |
| **Claimed result** | Ryzen 9700X, ms per query, simdphrase SIMD vs Meilisearch (80% of measured): 'you can go' 0.0041 vs 6.6274 (8.2843 measured), 1616.4390x; 'and you are in the most' 0.0266 vs 11.8306 with 0 vs 3318 results; 'is common in' 14.0448 vs 3.6056 (0.2567x); 'beat Meilisearch in 49/53 queries' |
| **Workload** | 53 phrase queries over the answer text of MS MARCO (3.2M documents, about 20 GB), single thread, warm |
| **Metric** | latency per query (mean of 1000 runs after 20 warm-up) |
| **Hardware** | AMD Ryzen 7 9700X, 64 GB RAM |
| **OS** | Linux (NixOS) |
| **Measured** | 2025-01 |
| **Last commit** | 2025-03-04 |
| **Platforms** | x86-64 with AVX-512 (VP2INTERSECT for the fastest path); naive fallback elsewhere |
| **Install** | cargo add simdphrase |
| **Links** | [repository](https://github.com/Gab-Menezes/simdphrase) · [documentation](https://docs.rs/simdphrase) · [benchmark](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html) |

## Verdict

The headline 'up to 1600x' compares a library call against a full search server over HTTP, and the Meilisearch column is not measured time but 80% of it, a discount the author picks to account for server overhead. The biggest ratios come from queries made of very common words ('you can go': 0.0041 ms vs 6.6274 ms), which simdphrase can answer from token pairs it pre-merges at indexing time, and from queries where it returns far fewer hits than Meilisearch ('and you are in the most': 0 results vs 3318, 444.7594x), where the tokenisers differ. Meilisearch was faster on 4 of 53 queries (e.g. 'is common in', 0.2567x). The per-query latencies are real, but the 1600x is not a like-for-like comparison.

**Why tier C:** First-party blog post with full source, the dataset (MS MARCO, 3.2M documents), the CPU, 20 warm-up and 1000 measured runs per query and all 53 query timings; the baseline adjustment and differing result counts weaken the comparison.

## Use it when

- Studying or embedding a very fast exact-phrase index over a static corpus on AVX-512 hardware

## Skip it when

- You need a search engine with ranking, typo tolerance and an API: Meilisearch does far more per query
- CPUs without AVX-512

## How it is fast

Stores postings as 'Roaringish' packed u64s (document id, position group and a 16-bit position bitmap) in LMDB via heed and rkyv, intersects them with AVX-512 (VP2INTERSECT or an emulation), shifting bitmaps to test adjacency, and pre-merges the most common tokens at indexing time so common-word phrases need fewer intersections.

## What it costs

- 74 GB index for a 20 GB corpus; long indexing with common-token merging

## Problems with the evidence

- Baseline is 80% of Meilisearch's measured time, by the author's assumption
- Result counts differ from Meilisearch on many queries
- Meilisearch timings include HTTP and JSON handling

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> TL;DR: I wrote a super fast phrase search algorithm using AVX-512 and achieved wins up to 1600x the performance of Meilisearch.
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> So to be fair, we will say that the time spent on the query itself is 80% of the total time (i.e 20% of the time was spent on Meilisearch internals).
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> I used the latest version of Meilisearch available on nixpkgs (1.11.3) at the time of writing.
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> you can go 0.0041 0.0045 6.6274 8.2843 16947 20754 1616.4390x
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> and you are in the most 0.0266 0.1630 11.8306 14.7882 0 3318 444.7594x
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> is common in 14.0448 32.1616 3.6056 4.5070 10134 13558 0.2567x
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> We beat Meilisearch in 49/53 queries, achieving performance increases ranging from 1.5x to 1600x.
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> Desktop (final results on this system): 9700x - 64GB (Spoiler)
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

> The good thing about merging common tokens is that they are the most expensive in general to compute the intersection, so removing them makes things a lot faster.
>
> — [gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-in…](https://gab-menezes.github.io/2025/01/13/using-the-most-unhinged-avx-512-instruction-to-make-the-fastest-phrase-search-algo.html)

</details>
