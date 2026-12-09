# dada2-rs (DADA2 amplicon denoising)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `LGPL-3.0-only` · 🟢 active

> A Rust reimplementation of the DADA2 amplicon denoising pipeline that runs 7.5-13x faster than R DADA2 end to end on the same node.

| | |
|---|---|
| **Beats** | R DADA2 1.42.0 on R 4.6.2 |
| **Claimed result** | MiSeq SOP (384 samples): 95.1 s vs 711.3 s (7.5×); NovaSeq 16S (30 samples): 303.6 s vs 3986.5 s (13.1×); PacBio HiFi (95 samples), k=5: 690.7 s vs 5432.1 s (7.9×) |
| **Workload** | Pooled DADA2 pipeline (filter, learn errors, denoise, merge, table, chimera removal) on MiSeq, NovaSeq and PacBio HiFi amplicon datasets |
| **Metric** | End-to-end wall time and peak RSS |
| **Hardware** | hpcbioamd node, 252 cores (exclusive), 48 threads, --numa bind |
| **OS** | Linux |
| **Toolchain** | dada2-rs 0.5.0-6a7092c, release-native profile; R 4.6.2 with DADA2 1.42.0 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS |
| **Install** | cargo install dada2-rs |
| **Links** | [repository](https://github.com/HPCBio/dada2-rs) · [documentation](https://dada2-rs.readthedocs.io) · [benchmark](https://github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94bd3cb/docs/results.md) |

## Verdict

Function-by-function runs on one exclusive 252-core node with 48 threads for both stacks give 7.5x (MiSeq SOP), 13.1x (NovaSeq) and 7.9x (PacBio, k=5) end to end, with per-step tables and a public harness. The page itself warns that several steps win mainly through threading, that make_table is slower, and that memory is higher on NovaSeq (1.2x of R).

**Why tier A:** Public benchmark harness, pinned versions of both stacks, container image for R, build profile and the node described; first-party.

## Use it when

- You denoise hundreds of amplicon samples and R DADA2 dominates pipeline time

## Skip it when

- You need R DADA2's exact ecosystem (phyloseq integration in one R session)
- Memory is tight on NovaSeq-scale merges: peak RSS was 1.2x of R there

## How it is fast

A reworked k-mer screen and pairwise aligner in the denoising and error-learning steps, per-sample work threaded across cores, and chimera removal that skips alignments that cannot change a call.

## What it costs

- Higher memory than R on some steps and modes (6.5x in NovaSeq per-sample mode)

## Problems with the evidence

- Some steps are faster mainly because they are threaded, not reworked
- R itself got about 2x faster between June and November 2026, so older speedups are not comparable
- First-party benchmark on the authors' cluster

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | MiSeq SOP (384 samples) | 95.1 | 711.3 | **7.5×** | 2669 | 5764 | **0.5×** | | NovaSeq 16S (30 samples, pre-filtered) | 303.6 | 3986.5 | **13.1×** | 10863 | 8785 | *1.2×* | | PacBio HiFi (95 samples), k=5 | 690.7 | 5432.1 | **7.9×** | 11380 | 39713 | **0.3×** |
>
> — [github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94…](https://github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94bd3cb/docs/results.md)

> - R 4.6.2 with DADA2 1.42.0 in the TADA image `ghcr.io/hpcbio/tada:r4.6.2-dada2-1.42.0`,
>
> — [github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94…](https://github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94bd3cb/docs/results.md)

> - Pooled denoising, 48 threads, `--numa bind` on both stacks, one exclusive node   (hpcbioamd, 252 cores).
>
> — [github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94…](https://github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94bd3cb/docs/results.md)

> The other steps are multithreaded, with fewer optimizations.
>
> — [github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94…](https://github.com/HPCBio/dada2-rs/blob/c391ec3fec447492d2286d2cd592c01ec94bd3cb/docs/results.md)

</details>
