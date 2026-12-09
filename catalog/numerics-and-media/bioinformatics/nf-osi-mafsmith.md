# mafsmith (Rust reimplementation of vcf2maf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust vcf2maf with field-for-field identical output: 47.6x faster than vcf2maf.pl on one core and 79.4x on 16 cores for pre-annotated VCFs.

| | |
|---|---|
| **Beats** | vcf2maf.pl (Perl, mskcc/vcf2maf), the gold-standard VCF-to-MAF converter, run with --inhibit-vep on pre-annotated VCFs |
| **Claimed result** | Conversion only, about 4M variants per sample: 11.755 s on 1 core vs 559.073 s for vcf2maf.pl (47.6×); 7.050 s on 16 cores (79.4×); preprint: approximately 80-fold (range 74.3–84.1×); end-to-end with fastVEP vs VEP 25–83× |
| **Workload** | Converting seven GIAB NIST v4.2.1 GRCh38 VCFs (HG001-HG007, about 3.9-4.0M variants each) to MAF, conversion step only. |
| **Metric** | time (mean wall clock) |
| **Hardware** | AWS c6a.4xlarge (AMD EPYC 7R13, 16 vCPU, 30 GiB RAM) |
| **Measured** | 2026 |
| **Last commit** | 2026-06-23 |
| **Platforms** | Linux and macOS (build from source) |
| **Install** | cargo build --release (from a clone) |
| **Links** | [repository](https://github.com/nf-osi/mafsmith) · [documentation](https://doi.org/10.64898/2026.05.12.724685) · [benchmark](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md) |

## Verdict

On an AWS c6a.4xlarge over seven GIAB samples of about 4M variants each, converting pre-annotated VCFs, mafsmith took 11.755 s on one core against 559.073 s for single-threaded vcf2maf.pl (47.6x) and 7.050 s on 16 cores (79.4x). It produced zero conversion differences against vcf2maf across 23 datasets when both used the same VEP cache. The preprint's headline 'approximately 80-fold' is the 16-core figure; the like-for-like single-core gain is about 48x, which still holds.

**Why tier A:** First-party, but the instance type and CPU, datasets, flags, per-sample results and scripts are in the repository; the Rust toolchain is not stated.

## Use it when

- Converting many annotated tumour or germline VCFs to MAF
- Pipelines that already annotate with fastVEP or VEP and only need the conversion

## Skip it when

- You need annotation identical to Ensembl VEP: by default mafsmith annotates with fastVEP

## How it is fast

Compiled Rust parsing and allele normalisation in one pass with parallel chunks instead of vcf2maf.pl's per-line Perl processing; end to end it also swaps Ensembl VEP for fastVEP.

## Problems with the evidence

- First-party benchmark
- The headline 80x uses 16 cores against single-threaded Perl; one core gives 47.6x

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> When both tools are run with the same Ensembl VEP annotation cache, mafsmith  vcf2maf produces 0 conversion differences versus vcf2maf across 23 diverse datasets aligned to GRCh38 or GRCh37.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1210250…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1210250%20AND%20SRC:PPR&format=json&resultType=core)

> mafsmith achieves approximately 80-fold faster conversion of pre-annotated VCFs (range 74.3–84.1×), enabling faster and cheaper conversion of vcfs to mafs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1210250…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1210250%20AND%20SRC:PPR&format=json&resultType=core)

> Benchmarked on 7 GIAB NIST v4.2.1 GRCh38 samples (HG001–HG007, ~3.9–4.0M variants each), conversion step only (`--skip-annotation` / `--inhibit-vep`), on an AWS c6a.4xlarge (AMD EPYC 7R13, 16 vCPU, 30 GiB RAM):
>
> — [github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505e…](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md)

> | `mafsmith` (16-core)       | 7.050 ± 0.371 s    | ~559,000   | **79.4×** |
>
> — [github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505e…](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md)

> | `mafsmith` (1-core)        | 11.755 ± 0.462 s   | ~335,000   | **47.6×** |
>
> — [github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505e…](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md)

> | `vcf2maf.pl --inhibit-vep` | 559.073 ± 17.016 s | ~7,000     | —         |
>
> — [github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505e…](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md)

> Full end-to-end pipeline (mafsmith + fastVEP vs. vcf2maf.pl + VEP): **25–83×** faster depending on VEP fork count.
>
> — [github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505e…](https://github.com/nf-osi/mafsmith/blob/e009e984560671c941f709f7c16dbe6505ee1f29/README.md)

</details>
