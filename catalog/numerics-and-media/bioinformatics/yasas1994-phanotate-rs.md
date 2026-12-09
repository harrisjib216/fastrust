# PHANOTATE-rs (Rust port of the PHANOTATE phage gene caller, with Python bindings, against Python PHANOTATE)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (CLI and library) with PyO3 Python bindings` · `GPL-3.0` · 🟢 active

> Rust port of the PHANOTATE phage gene caller that matched its calls on 97 of 100 genomes and ran ~10-15x faster per genome, ~76x on a 100-genome batch.

| | |
|---|---|
| **Beats** | PHANOTATE, the Python gene caller for bacteriophage genomes that phage annotation pipelines use |
| **Claimed result** | 100 genomes (~5.8 MB): Python PHANOTATE ~9 min 39 s vs PHANOTATE-rs ~7.6 s single-thread (~76×) and ~1.5 s multi-thread (~386×). Single genomes, single thread: phiX174 5.4 kb ~6 ms (~10×), Lambda 48.5 kb ~46 ms (~12×), T4 169 kb ~100 ms (~15×). Output: 10,352 vs 10,350 ORFs, 10,346 shared, Jaccard 0.9990 |
| **Workload** | Calling genes on bacteriophage genomes: phiX174, Lambda and T4 singly, and a batch of 100 diverse phage genomes |
| **Metric** | wall time (approximate), plus agreement of predicted ORFs with Python PHANOTATE |
| **Hardware** | Intel Core i7-14700HX |
| **Toolchain** | PHANOTATE-rs release build; Python PHANOTATE version not stated |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux and macOS binaries; crates.io, PyPI, Bioconda and Homebrew |
| **Install** | conda install -c bioconda phanotate-rs (or pip install phanotate-rs, cargo install phanotate-rs) |
| **Links** | [repository](https://github.com/Yasas1994/PHANOTATE-rs) · [documentation](https://docs.rs/phanotate-rs) · [benchmark](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md) |

## Verdict

On 100 phage genomes (~5.8 MB) the port took ~7.6 s on one thread against ~9 min 39 s for Python PHANOTATE (~76x), and ~1.5 s multithreaded, while predicting 10,352 ORFs against 10,350 with 10,346 shared (Jaccard 0.9990; 97 of 100 genomes identical). Single genomes ran ~10-15x faster (T4, 169 kb: ~100 ms). The Python timings are approximate and their harness is not published, and the per-genome and batch ratios differ enough that Python start-up per genome probably inflates the batch figure.

**Why tier C:** First-party; the CPU is named and Rust timings come from a criterion benchmark in the repository, but the Python side is reported only as rounded times with no script, and Python PHANOTATE's version is not stated.

## Use it when

- You annotate many phage genomes or metagenomic viral contigs and Python PHANOTATE's minutes per batch are the bottleneck
- You want PHANOTATE-compatible calls from a single binary or a Python import

## Skip it when

- You need bit-identical output to Python PHANOTATE on every genome (3 of 100 differed by a few start codons)
- You annotate a single small genome, where either tool finishes in seconds

## How it is fast

ORF enumeration, Shine-Dalgarno scoring with byte patterns instead of string matching, the GC frame plot and the longest-path search over the gene graph (topological relaxation) all run in compiled Rust with log-space weights and a precomputed reverse complement; genomes in a batch run in parallel.

## What it costs

- GPL-3.0
- Optional model-based ORF scoring changes predictions away from the original heuristic

## Problems with the evidence

- Python timings are rounded and their method is not published
- Batch speedup (~76x) is much larger than per-genome speedups (~10-15x), suggesting per-run Python overhead in the batch
- One laptop CPU

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | phiX174 | 5.4 kb | ~6 ms | ~10× | | Lambda (NC_001416) | 48.5 kb | ~46 ms | ~12× | | T4 (NC_000866) | 169 kb | ~100 ms | ~15× |
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

> A batch run on 100 diverse phage genomes (total ~5.8 MB) was used to validate prediction accuracy:
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

> | **Runtime** | ~9 min 39 s | ~7.6 s | ~1.5 s | | **Speedup** | — | **~76×** | **~386×** | | **Total ORFs predicted** | 10,350 | 10,352 | | **Intersection (both predict)** | — | 10,346 |
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

> | **Perfectly matching genomes** | — | 97 / 100 (97%) |
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

> | **ORF-level Jaccard similarity** | — | **0.9990** |
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

> Benchmarks were run on an Intel 14700HX. Your results may vary.
>
> — [github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f…](https://github.com/Yasas1994/PHANOTATE-rs/blob/b3e91552970abffd022307abd70f9edd1f02dbb4/README.md)

</details>
