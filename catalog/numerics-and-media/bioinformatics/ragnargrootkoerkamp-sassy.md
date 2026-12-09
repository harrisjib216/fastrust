# Sassy (SIMD approximate DNA/ASCII pattern search, against Edlib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD approximate string matcher for short DNA patterns, peer-reviewed at 4-15x faster than Edlib and up to 2 Gbp/s.

| | |
|---|---|
| **Beats** | Edlib (C/C++ edit-distance library, infix/HW mode) for finding all matches with up to k errors; Parasail and SWOffinder as secondary references |
| **Claimed result** | Sassy1 4-15x faster than Edlib for patterns up to length 1000 bp, up to 2 Gbp/s; 100x faster than SWOffinder (CRISPR, 61 guides); Sassy2 an additional 10-50x (short texts) and 2.5-4.5x (long texts) over Sassy1 |
| **Workload** | Searching short (20-1000 bp) DNA patterns with up to k edits in synthetic texts, a human genome (CRISPR off-targets) and Nanopore reads |
| **Metric** | text throughput (Gbp/s) and wall time |
| **Toolchain** | Stable Rust; README recommends -C target-cpu=native (AVX2 or AVX-512, NEON) |
| **Measured** | 2026 |
| **Last commit** | 2026-11-21 |
| **Platforms** | x86-64 with AVX2 (AVX-512 for Sassy2) and AArch64 NEON; CLI, Python, C and R/DuckDB bindings |
| **Install** | cargo add sassy (library) or cargo install sassy |
| **Links** | [repository](https://github.com/RagnarGrootKoerkamp/sassy) · [documentation](https://docs.rs/sassy) · [benchmark](https://github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102ca4e53dcff990b2/doc/abstract.md) |

## Verdict

Peer-reviewed (Bioinformatics, May 2026): Sassy1 is reported 4-15x faster than Edlib for patterns up to 1000 bp, reaching up to 2 Gbp/s, and 100x faster than SWOffinder for CRISPR off-target search; Sassy2 adds 10-50x on short texts when batch-searching many short patterns. The comparison harness (evals/) is public and runs Edlib and Sassy through the same driver on synthetic data.

**Why tier C:** First-party, peer-reviewed paper with a public eval harness (evals/ scripts and CSVs); the repository does not state the benchmark CPU or rustc flags beyond recommending target-cpu=native.

## Use it when

- Finding all approximate occurrences of short patterns (primers, guides, barcodes) in genomes or reads
- Batch-searching many short equal-length patterns

## Skip it when

- You need full alignments of long sequences (global alignment tools fit better)
- Targets without 256-bit SIMD, where it falls back to slower paths

## How it is fast

Myers' bit-parallel edit-distance algorithm tiled along the text: the text is split into four chunks processed in the four lanes of an AVX2 vector (Sassy1); Sassy2 searches many equal-length patterns in parallel, one per AVX-512 lane, after a suffix filter.

## What it costs

- Best with target-cpu=native builds; prebuilt binaries use cargo-multivers for AVX-512

## Problems with the evidence

- First-party evaluation; hardware not stated in the repository
- Speedups vary with pattern length and k

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Sassy1 is 4-15x faster than Edlib for patterns up to length 1000 bp, and reaches a text throughput up to 2 Gbp/s. For CRISPR off-target detection of 61 guides in a human genome, Sassy is 100x faster than SWOffinder and only slightly slower than CHOPOFF, while not requiring an index.
>
> — [github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102…](https://github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102ca4e53dcff990b2/doc/abstract.md)

> When searching many short patterns, Sassy2 is an additional 10-50x faster than Sassy1 for short (<200 bp) texts and 2.5-4.5x faster for long (>8 kbp) texts.
>
> — [github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102…](https://github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102ca4e53dcff990b2/doc/abstract.md)

> > Rick Beeloo and Ragnar Groot Koerkamp.   > Sassy: fuzzy Searching DNA Sequences using SIMD   > Bioinformatics, May 2026.
>
> — [github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102…](https://github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102ca4e53dcff990b2/README.md)

> - Section 3: synthetic results of Sassy vs Edlib
>
> — [github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102…](https://github.com/RagnarGrootKoerkamp/sassy/blob/e625576868d84876372640102ca4e53dcff990b2/evals/README.md)

</details>
