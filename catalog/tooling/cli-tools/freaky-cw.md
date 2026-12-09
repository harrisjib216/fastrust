# cw (Count Words)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A wc clone that counted lines 3.4-4.2x and UTF-8 characters 30-70x faster than FreeBSD and GNU coreutils 8.30 wc in 2019.

| | |
|---|---|
| **Beats** | FreeBSD 12 wc and GNU coreutils 8.30 wc (gwc) |
| **Claimed result** | cw -l 3.44x faster than wc and 4.17x faster than gwc; cw -lL 1.73x and 15.07x; default counts 1.45x and 2.05x; cw -m 70.36x faster than wc and 30.21x faster than gwc on the Pickwick Papers XML, 84.74x and 124.21x on a UTF-8 test page; 12 threads over many files 11.55x faster than wc and 17.31x faster than gwc |
| **Workload** | hyperfine runs of wc-style counts (lines, max line length, chars, words) on a 341 MB XML file of the Pickwick Papers, a UTF-8 HTML test page, and a list of files fed through xargs |
| **Metric** | time (wall clock, hyperfine relative speed) |
| **Hardware** | 2.1GHz Westmere Xeon |
| **OS** | FreeBSD 12 |
| **Measured** | 2019-01 |
| **Last commit** | 2021-03-09 |
| **Platforms** | Unix-like systems and Windows (anywhere Rust builds) |
| **Install** | cargo install cw |
| **Links** | [repository](https://github.com/Freaky/cw) · [documentation](https://docs.rs/crate/cw) · [benchmark](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md) |

## Verdict

The hyperfine results hold for the 2019 setup: cw -l was 3.44x faster than FreeBSD wc and 4.17x faster than GNU wc 8.30, and cw -m was 70.36x and 30.21x faster. GNU wc has since closed most of these gaps: coreutils 9.0 made wc -l up to 5 times faster with AVX2, and 9.10 and 9.12 sped up wc -l on Neon and wc -m by up to 14x on ASCII. The author also notes that gwc was pessimised by FreeBSD's weak memchr, and cw ignores locale.

**Why tier C:** First-party hyperfine summaries with the OS, CPU and coreutils version stated; the test files aren't published and no rustc version or build flags are given for these runs.

## Use it when

- You count lines or UTF-8 characters in many large files on a system with an old wc, or want --threads over a file list

## Skip it when

- You have GNU coreutils 9.0 or later, whose wc -l uses AVX2 (and Neon since 9.10)
- You need locale-aware counting; cw never looks at the locale

## How it is fast

Line counts use the bytecount crate's SIMD byte counting, line-length counts use memchr, character counts use a bytecount fast path that counts UTF-8 lead bytes instead of decoding, and --threads counts several files in parallel. It works on bytes and ignores the locale.

## What it costs

- Byte-oriented: no locale support and only UTF-8 for -m
- Parallelism only across files, not within one file

## Problems with the evidence

- Measured in January 2019 against coreutils 8.30; GNU wc -l and wc -m have since been vectorised
- The author notes gwc was pessimised by FreeBSD's weak memchr; GNU wc on glibc would have been faster
- Test files aren't published
- The 11.55x and 17.31x multi-file numbers compare 12 cw threads against single-threaded wc

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> 'cw -l Dickens_Charles_Pickwick_Papers.xml' ran     3.44 ± 0.04 times faster than 'wc -l Dickens_Charles_Pickwick_Papers.xml'     4.17 ± 0.05 times faster than 'gwc -l Dickens_Charles_Pickwick_Papers.xml'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> 'cw -lL Dickens_Charles_Pickwick_Papers.xml' ran     1.73 ± 0.01 times faster than 'wc -lL Dickens_Charles_Pickwick_Papers.xml'    15.07 ± 0.07 times faster than 'gwc -lL Dickens_Charles_Pickwick_Papers.xml'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> 'cw Dickens_Charles_Pickwick_Papers.xml' ran     1.45 ± 0.01 times faster than 'wc Dickens_Charles_Pickwick_Papers.xml'     2.05 ± 0.00 times faster than 'gwc Dickens_Charles_Pickwick_Papers.xml'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> 'cw -m Dickens_Charles_Pickwick_Papers.xml' ran    30.21 ± 0.39 times faster than 'gwc -m Dickens_Charles_Pickwick_Papers.xml'    70.36 ± 0.91 times faster than 'wc -m Dickens_Charles_Pickwick_Papers.xml'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> 'cw -m test-utf-8.html' ran    84.74 ± 1.12 times faster than 'wc -m test-utf-8.html'   124.21 ± 1.64 times faster than 'gwc -m test-utf-8.html'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> 'xargs <files cw --threads=12' ran     2.01 ± 0.03 times faster than 'xargs <files cw --threads=4'     7.07 ± 0.09 times faster than 'xargs <files cw'    11.55 ± 0.15 times faster than 'xargs <files wc'    17.31 ± 0.23 times faster than 'xargs <files gwc'
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> These tests are on FreeBSD 12 on a 2.1GHz Westmere Xeon.  `gwc` is from GNU coreutils 8.30 - note its performance here is rather pessimised in some areas by FreeBSD's rather weak `memchr` implementation.
>
> — [github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/…](https://github.com/Freaky/cw/blob/9bd1157310533179fa1a8d1ec53b3363342e55a2/README.md)

> wc is up to 5 times faster when counting only new line characters,   where avx2 instructions are supported.
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

> 'wc -m' counts ASCII up to 14x faster, and UTF-8 up to 7x faster.
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

</details>
