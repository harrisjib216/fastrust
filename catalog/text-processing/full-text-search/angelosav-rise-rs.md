# RISE (Rust inverted index library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust inverted-index library (PEF, BIC, block-max WAND/MaxScore); up to 2x faster than PISA on block-max MaxScore, but the C++ ds2i stays 10-20% faster on ranked OR, WAND and MaxScore.

| | |
|---|---|
| **Beats** | PISA and ds2i, the C++ research inverted-index libraries (same indexes, block size 128); not Lucene or Tantivy |
| **Claimed result** | Mean query time, ms, CW09 with StreamVByte (ranked OR / WAND / MaxScore / BMW / BMMS, variable blocks): RISE 72.9 / 9.7 / 6.8 / 3.2 / 3.9; PISA 110.9 / 9.5 / 5.9 / 3.7 / 8.5; ds2i 64.2 / 9.1 / 5.2 / 3.6 / -. CCNews SVB: RISE 61.8 / 10.1 / 7.2 / 2.9 / 5.4; PISA 94.2 / 11.2 / 7.0 / 3.4 / 9.7; ds2i 51.5 / 9.8 / 5.6 / 3.3. BMMS speedup up to 2x over PISA |
| **Workload** | Top-k query processing over in-memory inverted indexes of ClueWeb09-B (50M documents) and CC-News (43.5M), reordered with recursive graph bisection, single-threaded, with StreamVByte, partitioned Elias-Fano and BIC compression. |
| **Metric** | time per query |
| **Hardware** | Intel Core Ultra 7 265K (20 cores), 128 GB RAM |
| **OS** | Ubuntu 25.04 (kernel 6.14.0-37-generic) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-07 |
| **Platforms** | Any Rust target; no non-Rust dependencies |
| **Install** | Git dependency (rise 0.1.0); built with the provided justfile |
| **Links** | [repository](https://github.com/AngeloSav/rise-rs) · [benchmark](https://arxiv.org/html/2606.07187v1) |

## Verdict

The RISE paper (CIKM 2026) claims it matches or surpasses PISA and ds2i. It beats PISA on ranked OR (72.9 vs 110.9 ms on CW09 with StreamVByte) and on block-max MaxScore (3.9 vs 8.5 ms, the advertised 2x), and is fastest on block-max WAND. But ds2i is faster on the standard ranked OR, WAND and MaxScore algorithms (e.g. 64.2 vs 72.9 ms and 5.2 vs 6.8 ms), and PISA is slightly faster than RISE on WAND and MaxScore. The win is limited to block-max algorithms and to PISA, a 10-20% loss to ds2i elsewhere.

**Why tier C:** First-party (RISE's authors); the CPU, RAM and OS are stated and the code is public with experiment instructions, but compiler versions are not given.

## Use it when

- You want a pure-Rust research library for inverted-index compression and top-k query processing
- Block-max WAND or MaxScore over large web collections

## Skip it when

- You need a full search engine (analysis, updates, persistence): use Tantivy or Lucene
- Ranked OR or plain WAND/MaxScore, where ds2i was faster

## How it is fast

Posting lists are compressed with partitioned Elias-Fano and related codecs behind traits that the compiler monomorphizes and inlines; block-max metadata with variable-size blocks lets WAND/MaxScore skip whole blocks. The authors attribute beating PISA to PISA's heavier C++ abstractions inhibiting inlining.

## What it costs

- A 0.1.0 research library without index updates or a query language

## Problems with the evidence

- First-party benchmark by RISE's authors (also the ds2i authors' group)
- No comparison with Lucene or Tantivy, the practical defaults
- Indexes fully loaded in memory; single-threaded

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> variable R-OR WAND MaxScore BMW BMMS index lib CW09 svb RISE 72.9 9.7 6.8 3.2 3.9 PISA 110.9 9.5 5.9 3.7 8.5 DS2I 64.2 9.1 5.2 3.6 -
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> CCNews svb RISE 61.8 10.1 7.2 2.9 5.4 PISA 94.2 11.2 7.0 3.4 9.7 DS2I 51.5 9.8 5.6 3.3 -
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> For the standard union algorithms (Ranked OR, WAND, MaxScore), DS2I remains the best performer, especially when the number of documents is large.
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> For block-max algorithms, RISE is reliably faster than both PISA and DS2I on BMW, in both static and variable partitioning. Furthermore, the BMMS implementation in RISE is much faster than the one in PISA, with a speedup of up to 2 × 2\times in the variable-block version of the algorithm.
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> The tests have been performed on a machine with an Intel Core Ultra 7 265K 20-core CPU, 8 of which are performance cores with a base frequency of 3.9 GHz. The system is equipped with 128 GB of RAM and is running Ubuntu 25.04 (kernel ver. 6.14.0-37-generic).
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> The indexes are fully loaded into memory before each experiment, and queries are run in single-threaded mode.
>
> — [arxiv.org/html/2606.07187v1](https://arxiv.org/html/2606.07187v1)

> A high-performance inverted index library written in Rust, implementing **Partitioned Elias-Fano** encoding and related compression schemes for information retrieval.
>
> — [github.com/AngeloSav/rise-rs/blob/60fb4985ee857f652acf91b39e8e155cb…](https://github.com/AngeloSav/rise-rs/blob/60fb4985ee857f652acf91b39e8e155cb22f34ed/README.md)

</details>
