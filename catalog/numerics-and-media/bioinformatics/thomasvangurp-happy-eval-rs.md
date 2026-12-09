# happy-eval (variant-call benchmarking, against hap.py with vcfeval)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary replacement for hap.py with vcfeval-style haplotype matching: chr21 benchmarks in 1-3 s instead of 24-142 s, with matching TP/FN counts.

| | |
|---|---|
| **Beats** | Illumina hap.py 0.3.15 with --engine=vcfeval (RTG Tools), the GA4GH standard for comparing variant calls with a truth set |
| **Claimed result** | AMD EPYC 7763, 4 vCPUs, NA12878 chr21: hg19 hap.py 51.40 s default, 23.88 s warm SDF vs 1.09 s (47.3×, 22.0× warm); hg38 + exons 142.13 s, 51.06 s vs 2.61 s (54.5×, 19.6× warm). Peak RAM 1,620 MB → 258 MB and 1,605 MB → 326 MB |
| **Workload** | Comparing Platinum Genomes NA12878 chr21 truth VCFs with query call sets (hg19, and hg38 GATK3 calls with exon stratification) over confident regions, ALL and PASS |
| **Metric** | wall time (one run each), peak RSS |
| **Hardware** | GitHub Actions ubuntu-latest, AMD EPYC 7763, 4 vCPUs |
| **OS** | Linux |
| **Toolchain** | Static musl build, release profile with thin LTO and codegen-units = 1; hap.py 0.3.15 from a digest-pinned container |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux x86_64 and ARM64, macOS; static binary, container image, PyPI package |
| **Install** | cargo install happy-eval |
| **Links** | [repository](https://github.com/thomasvangurp/happy-eval-rs) · [documentation](https://docs.rs/happy-eval) · [benchmark](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/docs/benchmarks.md) |

## Verdict

In one CI workflow running both tools in the same container with the same thread count, it evaluated NA12878 chr21 in 1.09 s against 51.40 s for default hap.py (47.3x) and 23.88 s with a pre-built SDF and --no-roc (22.0x), with identical TP/FN counts and precision within 0.00005. Part of the default-mode gap is hap.py's one-off reference preprocessing, so the warm 20-22x is the fairer repeated-use figure.

**Why tier A:** First-party, but the comparison is a GitHub Actions workflow in the repository that pulls a pinned hap.py container and passes --threads $(nproc) to both tools; the CPU is named and the release profile is in Cargo.toml. Each configuration is timed once.

## Use it when

- Benchmarking variant callers against GIAB or Platinum Genomes truth sets in CI or large parameter sweeps
- Environments where installing hap.py's Python 2 and Java stack is a burden

## Skip it when

- You need hap.py's exact output for regulatory comparison: precision differed by 0.00004 on the README's check
- You need features of hap.py or vcfeval it does not cover

## How it is fast

It reimplements vcfeval's haplotype-playback matching and hap.py's summary and stratification output in one native process, with no Python driver, no JVM start-up for RTG and no SDF reference conversion, and splits each contig into chunks matched in parallel.

## What it costs

- A reimplementation that must keep up with hap.py and vcfeval semantics

## Problems with the evidence

- One timed run per configuration
- Default hap.py includes building RTG's SDF reference; warm-SDF ratios (19.6-22.0x) are the fair repeat-use comparison
- Built by a company that promotes a commercial GATK accelerator in the README
- Young project (0.2.x, December 2026)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Native Linux `x86_64` (`AMD EPYC 7763`, 4 vCPUs, [reproducible GitHub Actions log](https://github.com/thomasvangurp/happy-eval-rs/actions/runs/47388856327)) vs `hap.py 0.3.15 --engine=vcfeval` on Platinum Genomes NA12878 chr21:
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/README.md)

> | **NA12878 hg19** | 51.40 s | 23.88 s | **1.09 s** | **47.3×** *(22.0× warm)* | 1,620 MB → **258 MB** | | **NA12878 hg38 + exons** | 142.13 s | 51.06 s | **2.61 s** | **54.5×** *(19.6× warm)* | 1,605 MB → **326 MB** |
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/README.md)

> | Truth True Positives / False Negatives | 46,955 / 5,539 | 46,955 / 5,539 | ✅ **Exact** |
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/README.md)

> | Precision | `0.998089` | `0.998046` | ✅ **99.996%** |
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/README.md)

> | **NA12878 hg19** *(65k truth / 102k query)* | 51.40 s | 23.88 s | **1.09 s** *(1.35 s w/ `--write-vcf`)* | **47.3× / 22.0×** | 1,620 MB → **258 MB** |
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/docs/benchmarks.md)

> "--engine=vcfeval", "--threads", ncpu, "-o", "/work/happy_hg19_default",
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/.github/workflows/benchmark.yml)

> IMG="genonet/hap-py@sha256:03acabe84bbfba35f5a7234129d524c563f5657e1f21150a2ea2797f8e6d05f2"
>
> — [github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5…](https://github.com/thomasvangurp/happy-eval-rs/blob/26a7eb240c046375ff0d8d5cc6b68c7980c00e4c/.github/workflows/benchmark.yml)

</details>
