# guide-counter (CRISPR guide counting, against mageck count)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Drop-in replacement for mageck count: 8x faster (14x exact-only) on a 247M-read screen while matching about 40% more reads.

| | |
|---|---|
| **Beats** | mageck count (Python), the standard tool for counting guides in CRISPR screen FASTQs |
| **Claimed result** | Runtime (seconds, one thread): guide-counter 207, guide-counter --exact 115, mageck count 1658 |
| **Workload** | Count sgRNA guides in four FASTQ samples (plasmid plus three replicates, 9.8M-85M reads each) from Sanson et al. 2018 |
| **Metric** | total runtime in seconds on a single CPU thread |
| **Hardware** | Intel Core i9 MacBook Pro, single thread |
| **Last commit** | 2026-04-30 |
| **Platforms** | Linux, macOS (bioconda, cargo) |
| **Install** | conda install -c bioconda guide-counter, or cargo install guide-counter |
| **Links** | [repository](https://github.com/fulcrumgenomics/guide-counter) · [benchmark](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/comparison-data/runtimes.txt) |

## Verdict

On the Sanson et al. 2018 dataset (about 247M reads), single-threaded, guide-counter took 207 s with one mismatch allowed and 115 s exact-only, against 1658 s for mageck count: 8.0x and 14.4x (derived from page data). It also matched more reads per sample (e.g. RepA 69,491,160 vs 49,074,849), so it is faster while counting more. First-party, one laptop, and mageck's version isn't given.

**Why tier C:** First-party with raw runtime and count tables in the repo and the dataset named, but no mageck version, exact laptop model or timing script.

## Use it when

- Counting guides for pooled CRISPR screens before mageck test or similar analysis

## Skip it when

- Your library design needs indel-tolerant matching, which it doesn't do

## How it is fast

Samples the first reads to find the offsets where guides sit, then looks up the read substring at those offsets in a precomputed hash map of every guide and its one-mismatch variants (ahash), instead of mageck's Python matching.

## What it costs

- One-mismatch matching can, in principle, assign ambiguous reads; exact mode avoids that

## Problems with the evidence

- One dataset on one laptop; mageck version not stated
- Runtime plot and table are first-party

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> guide-counter	207 guide-couter --exact	115 mageck count	1658
>
> — [github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e…](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/comparison-data/runtimes.txt)

> guide-counter	RepA	69491160
>
> — [github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e…](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/comparison-data/read-counts.txt)

> mageck count	RepA	49074849
>
> — [github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e…](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/comparison-data/read-counts.txt)

> And the following plot shows the runtime for each of the three analyses performed using a single CPU core/thread on an Intel Core i9 powered MacBook Pro laptop:
>
> — [github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e…](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/README.md)

> It can be used as a faster, more accurate, drop in replacement for `mageck count`.
>
> — [github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e…](https://github.com/fulcrumgenomics/guide-counter/blob/f24de175282064773328e35baf03373e7e3b895d/README.md)

</details>
