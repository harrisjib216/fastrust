# daachorse (double-array Aho-Corasick)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Double-array Aho-Corasick that searched 1.1x to 4.3x faster than the aho-corasick crate in its authors' benchmarks, with far less memory than aho-corasick's DFA.

| | |
|---|---|
| **Beats** | aho-corasick 1.1.4, both the default NFA and AhoCorasickKind::DFA |
| **Claimed result** | Overlapping search, faster aho-corasick 1.1.4 mode vs daachorse 5.0.0 bytewise: Word100 2.01 vs 1.12 ms (1.8x), Word100K 9.05 vs 8.00 ms (1.13x; charwise 5.28 ms, 1.7x), o200k_base 23.13 vs 12.46 ms (1.9x), UniDic 40.72 vs 22.49 ms (1.8x; charwise 12.44 ms, 3.3x); leftmost-first: Word100 1.53 vs 0.69 ms (2.2x), Word100K 8.11 vs 7.44 ms (1.09x), o200k_base 34.80 vs 8.03 ms (4.3x), UniDic 17.11 vs 5.31 ms (3.2x) (ratios derived from page data) |
| **Workload** | Searching The Adventures of Sherlock Holmes for 100 to 100K English words, and Natsume's I Am a Cat for tiktoken o200k_base tokens or 675K UniDic Japanese words; overlapping, shortest, leftmost-longest and leftmost-first matching, timed with criterion. |
| **Metric** | time |
| **Hardware** | 12th Gen Intel Core i7-1270P (16 threads), 32 GiB RAM, power-saving mode |
| **OS** | Ubuntu 26.04 |
| **Measured** | 2026-08 |
| **Last commit** | 2026-10-18 |
| **Platforms** | Any Rust target; no SIMD intrinsics; no_std with alloc |
| **Install** | cargo add daachorse |
| **Links** | [repository](https://github.com/daac-tools/daachorse) · [documentation](https://docs.rs/daachorse) · [benchmark](https://github.com/daac-tools/daachorse/wiki/Performance-Comparison) |

## Verdict

In the authors' August 2026 run daachorse 5.0.0 is faster than the better of aho-corasick 1.1.4's NFA and DFA in every cell of the overlapping and leftmost-first tables, from 1.09x on 100K English words to 4.3x on the o200k_base token set, and it uses a fraction of the DFA's memory. The gap is smallest on large English word lists.

**Why tier B:** Besides the authors' own results (machine stated, benchmark code public but pinned to an older daachorse), VirusTotal's YARA-X team, which does not develop either crate, measured the same aho-corasick-to-daachorse swap on a real scanning workload.

## Use it when

- Matching large dictionaries or tokenizer vocabularies (thousands to hundreds of thousands of patterns), where aho-corasick's DFA grew to hundreds of MiB
- Searching Japanese or other multibyte text: use CharwiseDoubleArrayAhoCorasick, the fastest variant on UniDic

## Skip it when

- You search for a handful of patterns; the smallest measured set is 100 words
- You need case-insensitive matching, which daachorse leaves to the caller
- Memory matters most on English word lists: aho-corasick's NFA was the same size or smaller at 5K and 15K words

## How it is fast

The automaton is a compact double array: each state takes 12 bytes and a transition is an XOR and one array lookup, so large pattern sets stay cache-friendly. A Shift-Or prefilter over 2-grams skips stretches of the haystack that cannot contain a match, and the charwise variant steps on Unicode code points instead of UTF-8 bytes, which cuts the number of transitions on Japanese text.

## What it costs

- Extensive unsafe code in the automaton and its iterators
- No case-insensitive matching; haystacks must be str or [u8]
- MSRV 1.77, and breaking releases come quickly: 4.0.0 and 5.0.0 shipped nine days apart in 2026

## Problems with the evidence

- First-party run by the daachorse authors on one laptop in power-saving mode; rustc version not stated
- The public stringmatch-bench Cargo.toml pins daachorse =3.0.3, while the wiki reports v5.0.0, so the published code does not reproduce the reported configuration as-is
- Baseline is aho-corasick 1.1.4; 1.1.5 was released on 2026-08-03, days before the run
- An April 2026 version of the same chart had aho-corasick's DFA ahead of daachorse bytewise on Word15K (2.44 vs 3.97 ms); the current lead depends on the 4.0 and 5.0 changes (root table, q-gram prefilter)
- Search time only: build time is benchmarked in stringmatch-bench but not reported, and few-pattern workloads where aho-corasick can use its SIMD packed searcher were not measured
- Independently, VirusTotal's YARA-X team measured the swap from aho-corasick to daachorse in a real scanner (blog post of May 2026, YARA Forge rule set over 500 VirusTotal files totalling about 24 GB): whole-scan time fell from 57.584 s to 26.152 s, 2.20x; this is end-to-end scan time, not search time alone, and the team had contributed API changes to daachorse to make the switch but does not develop it.

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-10</summary>

> | Library                  | Word100 | Word5K  | Word15K | Word100K | cl100k_base | o200k_base | UniDic   |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | daachorse/bytewise | **1.12** | 2.08 | 2.08 | 8.00 | **11.63** | **12.46** | 22.49 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | daachorse/charwise | 1.25 | **2.01** | **1.83** | **5.28** | N/A | N/A | 12.44 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho_corasick/nfa | 2.01 | 9.34 | 9.74 | 12.04 | 29.86 | 33.72 | 40.72 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho_corasick/dfa | 2.01 | 4.16 | 5.21 | 9.05 | 20.26 | 23.13 | 43.85 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | daachorse/bytewise | **0.69** | **1.41** | **1.37** | 7.44 | **8.02** | **8.03** | 5.31 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho_corasick/nfa | 1.54 | 8.65 | 9.28 | 11.61 | 35.00 | 34.80 | 17.11 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho_corasick/dfa | 1.53 | 3.24 | 4.22 | 8.11 | 37.23 | 37.26 | 18.51 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho-corasick (NFA)       |     0.228 |     0.507 |     1.1 |      9.7 | 11.7 | 18.9 | 38.5 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | aho-corasick (DFA)       |     0.228 |    15.871 |    37.3 |    637.5 | 220.2 | 427.7 | 1775.3 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> | daachorse (bytewise)     |     0.077 |     0.509 |     1.2 |      8.7 | 4.0 | 7.9 | 30.7 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> * [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v1.1.4)
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> * daachorse (v5.0.0, this library)
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> - CPU: 12th Gen Intel® Core™ i7-1270P × 16  - Memory: 32GiB  - OS: Ubuntu 26.04
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> we conducted the experiments in power-saving mode.
>
> — [raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Com…](https://raw.githubusercontent.com/wiki/daac-tools/daachorse/Performance-Comparison.md)

> daachorse-bytewise,1.12,12.46,22.49
>
> — [github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117b…](https://github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117bd1ba4018f4/figures/overlapping.txt)

> aho-corasick (DFA),2.44,4.58,23.46,11.58
>
> — [github.com/daac-tools/daachorse/blob/472f3edd3100803ead69c5cf6b7c29…](https://github.com/daac-tools/daachorse/blob/472f3edd3100803ead69c5cf6b7c29d5b8f80e5b/figures/overlapping.txt)

> daachorse-bytewise,3.97,4.33,11.11,6.35
>
> — [github.com/daac-tools/daachorse/blob/472f3edd3100803ead69c5cf6b7c29…](https://github.com/daac-tools/daachorse/blob/472f3edd3100803ead69c5cf6b7c29d5b8f80e5b/figures/overlapping.txt)

> aho-corasick = "=1.1.4"
>
> — [github.com/daac-tools/stringmatch-bench/blob/b82e92b9520e946366cdfa…](https://github.com/daac-tools/stringmatch-bench/blob/b82e92b9520e946366cdfa0e857926965389f487/rust/Cargo.toml)

> daachorse = "=3.0.3"
>
> — [github.com/daac-tools/stringmatch-bench/blob/b82e92b9520e946366cdfa…](https://github.com/daac-tools/stringmatch-bench/blob/b82e92b9520e946366cdfa0e857926965389f487/rust/Cargo.toml)

> The data structure not only supports constant-time state-to-state traversal but also represents each state using only 12 bytes of memory.
>
> — [github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117b…](https://github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117bd1ba4018f4/README.md)

> a match-candidate prefilter based on 2-grams is enabled by default.
>
> — [github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117b…](https://github.com/daac-tools/daachorse/blob/7e94aa16917fd97c19f77f5791117bd1ba4018f4/README.md)

> Using the full rule set from [YARA Forge](https://yarahq.github.io/) across a corpus of 500 random VirusTotal files (totaling ~24GB)
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> | YARA-X (daachorse) | 26.152s | — |
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> | YARA-X (aho_corasick) | 57.584s | YARA-X with daachorse is 2.20x faster |
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> upstream contributions were made to `daachorse` to align its API closer to the familiar `aho_corasick` crate.
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> date: 2026-05-13T13:20:00+02:00
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

</details>
