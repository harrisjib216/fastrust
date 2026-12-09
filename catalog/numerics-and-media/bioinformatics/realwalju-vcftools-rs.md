# vcftools-rs (byte-identical VCFtools statistics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (libdeflate for BGZF decompression)` · `LGPL-3.0-only` · 🟢 active

> Byte-identical reimplementation of VCFtools' population-genetics statistics; 6-10x faster on one core and about 45x on 28 threads on 1000 Genomes chr22.

| | |
|---|---|
| **Beats** | VCFtools 0.1.17 (C++, single-threaded) for allele frequency, Hardy-Weinberg, heterozygosity, nucleotide diversity, Tajima's D and Weir & Cockerham Fst |
| **Claimed result** | 1000 Genomes chr22, i7-14700K: --freq 85.8 s (VCFtools) vs 10.7 s on 1 thread (8.0x) and 1.87 s on 28 threads (45.9x); --weir-fst-pop 83.1 s vs 9.3 s (9.0x) and 1.77 s (46.9x); --hardy 93.5 s vs 15.2 s (6.2x). Arabidopsis VCF: --het 13.9 s vs 6.4 s (2.2x) on 1 thread. |
| **Workload** | VCFtools population-genetics statistics on a BGZF VCF of 1000 Genomes Phase 3 chr22 and on the first 264,200 variants of 1001 Genomes Arabidopsis Chr1; outputs compared with cmp against VCFtools. |
| **Metric** | time |
| **Hardware** | Intel i7-14700K (20 cores / 28 threads) |
| **OS** | WSL2 Ubuntu 24.04 |
| **Toolchain** | Release profile with lto = "fat" and codegen-units = 1; rust-version 1.80, compiler version not stated |
| **Last commit** | 2026-09-22 |
| **Platforms** | Linux (prebuilt binaries); builds from source with Rust 1.80+ and a C compiler |
| **Install** | cargo install --git https://github.com/realwalju/vcftools-rs vcftools-rs, or bioconda vcftools-rs |
| **Links** | [repository](https://github.com/realwalju/vcftools-rs) · [benchmark](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md) |

## Verdict

On 1000 Genomes chr22 (1.1 M variants x 2,504 samples), every listed statistic ran 6.2-10.1x faster than VCFtools on one thread and 42-47x faster on 28 threads, with byte-identical output. On a 1001 Genomes Arabidopsis VCF with GT:GQ:DP columns, the single-thread gain falls to 2.2-3.0x because the vectorized fast path does not apply.

**Why tier A:** Scripts for fetching data, the baseline and the runs are in the repository with raw result tables; CPU, OS, median-of-3 timing and the release profile (fat LTO, one codegen unit) are stated. First-party, and the exact rustc version is not given (rust-version 1.80+).

## Use it when

- Your pipeline or a published analysis uses VCFtools Fst, pi, Tajima's D, --het or --hardy and you need identical numbers faster
- You have many cores: the 28-thread runs are about 45x faster

## Skip it when

- You can switch tools and output formats: plink2 computes the overlapping statistics in about 10.5 s on one thread on the same file
- Your VCF genotype columns carry GQ/DP fields and you run single-threaded: the gain drops to 2-3x

## How it is fast

BGZF blocks are decompressed in parallel with libdeflate, line-aligned chunks are processed on all cores and consumed in file order (floating-point sums stay in file order so rounding matches), rows of bare a|b genotypes are validated and decoded in one vectorizable pass with a branch-free allele histogram, and output is buffered instead of flushed per line.

## What it costs

- Covers only VCFtools' statistics, not its filtering-to-VCF or format-conversion features beyond those listed
- LGPL-3.0, following VCFtools

## Problems with the evidence

- First-party benchmark on one desktop under WSL2; no date given
- Written with AI assistance and validated by output comparison and differential fuzzing against VCFtools
- It deliberately reproduces VCFtools bugs, such as --site-pi overflow above about 23,000 diploid samples

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> 1000 Genomes Phase 3 chr22 (1,103,547 variants × 2,504 samples), Intel i7-14700K (20 cores / 28 threads), WSL2 Ubuntu 24.04. Wall-clock seconds, median of 3 runs (monotonic clock). Every output is byte-identical to VCFtools 0.1.17.
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--freq` | 85.8 | 10.7 (8.0×) | 1.87 (45.9×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--hardy` | 93.5 | 15.2 (6.2×) | 2.13 (43.9×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--missing-indv` | 78.5 | 7.7 (10.1×) | 1.86 (42.2×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--weir-fst-pop` (CEU vs YRI) | 83.1 | 9.3 (9.0×) | 1.77 (46.9×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--counts` | 85.4 | 10.6 (8.1×) | 1.80 (47.4×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--het` | 13.9 | 6.4 (2.2×) | 0.86 (16×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> | `--freq --minDP 3 --minGQ 20 --max-missing 0.8` | 34.5 | 11.4 (3.0×) | 1.17 (30×) |
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> Single-thread gains are smaller than on 1000 Genomes because these genotype columns are not bare `a|b` calls, so the vectorised fast path does not apply.
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> plink2 2.0.0a6.9 computing the overlapping statistics (`--freq`, `--hardy`, `--het`, `--missing`) from the same VCF takes about 10.5 s on 1 thread and 5.7 s on 28 threads
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> BGZF files are independent ~64 KB deflate blocks; batches of blocks are decompressed concurrently (libdeflate).
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> Rows whose genotypes are all 3-byte `a|b`/`a/b` columns are validated in one vectorisable pass and decoded without per-column branching; allele counts use a branch-free histogram.
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> `--site-pi` overflows above ~23,000 diploid samples
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> This reimplementation was written with AI assistance (Claude) and is validated by output comparison against VCFtools.
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/README.md)

> lto = "fat"
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/vcftools-rs/Cargo.toml)

> codegen-units = 1
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/vcftools-rs/Cargo.toml)

> license = "LGPL-3.0-only"
>
> — [github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f2…](https://github.com/realwalju/vcftools-rs/blob/52d9b3143aff655ba570c695888f28ad0d39988e/vcftools-rs/Cargo.toml)

</details>
