# xloci (sequence extraction from BED/GTF over FASTA or 2bit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust sequence extractor for BED or GTF over FASTA/2bit that is 1.6-10.6x faster than twoBitToFa, bedtools getfasta and gffread on BED input, slower on GTF.

| | |
|---|---|
| **Beats** | UCSC twoBitToFa, bedtools getfasta and gffread |
| **Claimed result** | 2bit + BED: 5.567 s vs twoBitToFa 58.787 s (10.56); FASTA + BED: 4.164 s vs bedtools getfasta 12.167 s (2.92) and gffread 6.550 s (1.57); 2bit + GTF: xloci 10.835 s vs gffread+twoBitToFa 5.215 s (xloci 2.08 slower) |
| **Workload** | Extracting spliced transcript sequences for GENCODE v44 from hg38 (FASTA or 2bit) with BED12 or GTF annotations |
| **Metric** | Mean wall time (hyperfine) |
| **Hardware** | AMD Ryzen 7 5700X, 128 GB RAM, 16 cores |
| **Toolchain** | hyperfine |
| **Last commit** | 2026-10-08 |
| **Platforms** | Linux, macOS (cargo, Docker) |
| **Install** | cargo install xloci |
| **Links** | [repository](https://github.com/alejandrogzi/xloci) · [documentation](https://docs.rs/xloci) · [benchmark](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md) |

## Verdict

With BED input xloci wins clearly: 5.567 s vs 58.787 s for twoBitToFa on 2bit (10.56x) and 4.164 s vs 12.167 s for bedtools getfasta (2.92x) and 6.550 s for gffread (1.57x) on FASTA. With GTF input it loses: converting with gffread and running twoBitToFa takes 5.215 s against 10.835 s for xloci on 2bit, and on FASTA a gffread + bedtools getfasta pipeline (5.230 s) beats xloci's 9.417 s, so the speedup holds only for BED.

**Why tier C:** First-party hyperfine tables with exact command lines and hardware; no Rust or tool versions.

## Use it when

- You extract many spliced sequences from BED12 against a 2bit or FASTA genome

## Skip it when

- Your annotations are GTF/GFF: a gffread conversion plus twoBitToFa or bedtools was faster in the same tables

## How it is fast

Memory-mapped, rayon-parallel parsing of annotations through the genepred crate and parallel extraction from the 2bit or FASTA reference.

## Problems with the evidence

- GTF paths are slower than conventional pipelines in the authors' own table
- First-party; one genome and annotation

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> > Benchamrk was done with hyperfine on a AMD Ryzen 7 5700X with 128 GB of RAM and 16 cores.
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `xloci -s tmp/hg38.2bit -o output -r tmp/gencode.v44.annotation.bed` | 5.567 ± 0.028 | 5.538 | 5.593 | 1.00 | | `twoBitToFa -bed=tmp/gencode.v44.annotation.bed tmp/hg38.2bit output.fa` | 58.787 ± 1.001 | 58.075 | 59.932 | 10.56 ± 0.19 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `xloci -s tmp/hg38.fa -o output -r tmp/gencode.v44.annotation.bed` | 4.164 ± 0.012 | 4.152 | 4.176 | 1.00 | | `bedtools getfasta -fi tmp/hg38.fa -bed tmp/gencode.v44.annotation.bed -split -name -fo output.fa` | 12.167 ± 0.116 | 12.047 | 12.277 | 2.92 ± 0.03 | | `gffread -w output.fa -g tmp/hg38.fa --in-bed tmp/gencode.v44.annotation.bed` | 6.550 ± 0.101 | 6.485 | 6.666 | 1.57 ± 0.02 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `xloci -s tmp/hg38.2bit -o output -r tmp/gencode.v44.annotation.gtf` | 10.835 ± 0.011 | 10.827 | 10.847 | 2.08 ± 0.00 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `gffread tmp/gencode.v44.annotation.gtf --bed -o transcripts.bed && cat -p --color never transcripts.bed \| choose :11  -o '\t' > tmp.bed && twoBitToFa -bed=tmp.bed tmp/hg38.2bit output.fa` | 5.215 ± 0.008 | 5.209 | 5.224 | 1.00 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `xloci -s tmp/hg38.fa -o output -r tmp/gencode.v44.annotation.gtf` | 9.417 ± 0.024 | 9.403 | 9.445 | 1.80 ± 0.01 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

> | `gffread tmp/gencode.v44.annotation.gtf --bed -o transcripts.bed && cat -p --color never transcripts.bed \| choose :11 -o '\t' > tmp.bed && bedtools getfasta -fi tmp/hg38.fa -bed tmp.bed -split -name -fo output.fa` | 5.230 ± 0.008 |
>
> — [github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca4…](https://github.com/alejandrogzi/xloci/blob/1c69fea4eaa325921f7d896e85a9eca47cba91dd/README.md)

</details>
