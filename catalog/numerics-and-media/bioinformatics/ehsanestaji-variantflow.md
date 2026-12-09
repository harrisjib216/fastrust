# VariantFlow (selective-execution VCF filtering and population statistics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust VCF engine that decodes only the fields a query needs: 8x faster than VCFtools on missingness and 5.9x on LD, but only 1.1-1.3x on pi, Fst and Tajima's D.

| | |
|---|---|
| **Beats** | VCFtools 0.1.17 for population summaries and bcftools filter for VCF filtering |
| **Claimed result** | Apple M5 Max, single-threaded, outputs matching VCFtools: missingness 128.27 s vs 1031.13 s on chr1 (8.04x) and 8.49x on chr22, LD 5.86x, frequency 3.68x, but site pi 1.08x, Fst 1.09x, Tajima's D 1.27x; indexed FILTER == "PASS" 122.95x to 272.73x faster than bcftools only where the index skips every chunk; FORMAT-rich filtering 4.74x to 17.78x faster than bcftools filter |
| **Workload** | 1000 Genomes high-coverage GRCh38 (3,202 samples): chr1/chr22 missingness and a 925,730-record chr22 SNV set for LD, frequency, heterozygosity, HWE, pi, Tajima's D and Fst; IGSR chr22 and DDBJ CHM13 cohorts for filtering. |
| **Metric** | wall time (/usr/bin/time; min of 2 runs or median of 5) |
| **Hardware** | Apple M5 Max (14-core CPU, 128 GB) |
| **OS** | macOS (arm64) |
| **Toolchain** | VariantFlow 1.5.0 release build; VCFtools 0.1.17; bcftools 1.23.1 |
| **Measured** | 2026-07-19 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Linux, macOS (cargo, Docker) |
| **Install** | cargo install vcf-fast (the crate keeps its original name) |
| **Links** | [repository](https://github.com/ehsanestaji/VariantFlow) · [documentation](https://doi.org/10.64898/2026.09.01.748643) · [benchmark](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md) |

## Verdict

The preprint's headlines are the best rows. Re-measured single-threaded on the Apple M5 Max named in the paper, with outputs matching VCFtools, missingness is 8.04-8.49x faster, LD 5.86x and allele frequency 3.68x, but site pi (1.08x), Weir-Cockerham Fst (1.09x), Hardy-Weinberg (1.23x) and Tajima's D (1.27x) are barely faster, and earlier pi and Fst figures did not reproduce. The 123-273x over bcftools applies only to FILTER == "PASS" where VariantFlow's prebuilt .vfi index proves no chunk can pass, with index-build time not in the ratio. Other predicates fell back to a full scan or did not beat bcftools. The project documents these limits itself.

**Why tier A:** First-party, but the host, versions, date, datasets, timing protocol and parity checks are in tracked reports with the harness in the repository.

## Use it when

- Repeated missingness, LD or frequency summaries over large cohort VCFs
- Field-limited filters on FORMAT-heavy VCFs

## Skip it when

- Pi, Fst, HWE or Tajima's D alone: the gain over VCFtools is small
- Predicates that most chunks satisfy, where the index cannot skip

## How it is fast

Compiles each filter or statistic to the minimal set of fields and decodes only those, skipping unused INFO, FORMAT and sample columns; an optional block index lets high-skip predicates jump whole chunks.

## What it costs

- Higher peak memory than VCFtools (about 9 vs 4 MB) in the popgen rows

## Problems with the evidence

- First-party benchmark on one Mac
- Indexed-filter speedups exclude index build time and hold only for high-skip predicates
- Earlier published LD (9.88x) and pi/Fst figures did not reproduce

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> An index-assisted  FILTER = PASS predicate ran 123–273x faster than bcftools where block metadata excludes most of the file.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1312954…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1312954%20AND%20SRC:PPR&format=json&resultType=core)

> - Host: Apple M5 Max, 14-core CPU, 128 GB unified memory, macOS (arm64)
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> - VCFtools: 0.1.17
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | missingness | chr1 full (~6.47M) | 128.27 | 1031.13 | 8.04x | 8.7 | 4.1 | matched (site+indv) |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | missingness | chr22 full (~1.07M) | 23.75 | 201.67 | 8.49x | 8.6 | 4.1 | matched (site+indv) |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | LD r^2 (max-dist 500) | chr22 925k | 75.9 | 444.9 | 5.86x | 9.0 | 4.2 | 15,232,310 pairs byte-identical |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | frequency | chr22 925k | 23.56 | 86.77 | 3.68x | 8.7 | 4.1 | 925,730 records identical |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | site pi | chr22 925k | 86.11 | 92.70 | 1.08x | 9.0 | 4.1 | matched |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | Tajima's D | chr22 925k | 100.15 | 127.05 | 1.27x | 27.1 | 13.8 | matched |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> | Weir-Cockerham Fst | chr22 925k | 84.90 | 92.14 | 1.09x | 9.3 | 4.7 | matched (50/50 split) |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> These M5 Max numbers are single-host, single-thread wall-clock measurements with output parity
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v29-m5max-popgen-reproduction.md)

> Do not generalize `.vfi` speedups from high-skip synthetic QUAL to all public predicates.
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v24-index-pushdown-benchmark.md)

> | 4158.36x vs default; 272.73x vs `bcftools` |
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/benchmark/reports/v24-index-pushdown-benchmark.md)

> v3.0 public matrix measured `FILTER == "PASS"` at 122.95x to 272.73x faster than bcftools
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/docs/public-benchmark-table.md)

> 4.74x to 17.78x faster than bcftools filter across DP/GQ/AD/selected-sample/mixed FORMAT expressions
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/docs/public-benchmark-table.md)

> Earlier releases quoted LD at 9.88× and missingness at 3.67–4.78×.
>
> — [github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf…](https://github.com/ehsanestaji/VariantFlow/blob/42c9673d6e6a302ce5167880cbf728eb1e30c46f/README.md)

</details>
