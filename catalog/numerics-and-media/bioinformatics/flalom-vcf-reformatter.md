# vcf-reformatter (VEP/SnpEff-annotated VCF to TSV, MAF and Parquet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust VCF-to-MAF/TSV converter; 1.65x to 7.84x faster than the Perl vcf2maf on three VEP-annotated files, the gap widening with annotation density.

| | |
|---|---|
| **Beats** | vcf2maf (MSKCC's Perl script) with --inhibit-vep for VCF-to-MAF conversion |
| **Claimed result** | MAF conversion vs vcf2maf: 0.75s vs 1.24s (1.65x) at 12,239 variants and 1.00 annotations per variant; 2.58s vs 5.47s (2.12x) at 34,415 and 2.01; 12.48s vs 97.79s (7.84x) at 92,216 and 12.05 |
| **Workload** | Converting three real VEP-annotated VCFs (12,239 to 92,216 variants, 1 to 12 annotations per variant) to MAF |
| **Metric** | wall-clock time (median of 5) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-09-19 |
| **Platforms** | Linux and macOS (Bioconda, crates.io, Docker) |
| **Install** | conda install -c bioconda vcf-reformatter (or cargo install vcf-reformatter) |
| **Links** | [repository](https://github.com/flalom/vcf-reformatter) · [documentation](https://docs.rs/vcf-reformatter) · [benchmark](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/README.md) |

## Verdict

In the project's release-validation harness (median of 5 runs on real VEP-annotated files), MAF conversion took 0.75 s, 2.58 s and 12.48 s against vcf2maf's 1.24 s, 5.47 s and 97.79 s: 1.65x, 2.12x and 7.84x faster, with the margin growing with annotations per variant. vcf-reformatter ran single-threaded by default and read the gzipped VCF while vcf2maf got a decompressed copy. The gain is modest on lightly annotated files.

**Why tier C:** First-party; the harness and its handicaps are committed, but the machine (macOS, judging by /usr/bin/time -l) and the rustc version are not stated, and the test files are not public.

## Use it when

- You convert many VEP-annotated VCFs to MAF, especially ones with many transcripts per variant
- You want Parquet output alongside MAF for column queries in polars or DuckDB

## Skip it when

- Your downstream tools depend on vcf2maf's exact output conventions and you cannot validate the differences
- Your files carry about one annotation per variant, where the gain was only 1.65x

## How it is fast

A compiled streaming parser that splits VEP CSQ annotations and classifies them in chunks, instead of vcf2maf's Perl per-line string processing and its calls out to samtools; peak memory stays roughly flat as inputs grow.

## What it costs

- MAF parity with vcf2maf is validated by the project's own scripts rather than guaranteed

## Problems with the evidence

- First-party benchmark; hardware not stated and the input files are not published
- vcf2maf was run through micromamba with samtools and tabix, which adds start-up cost that matters most on the smallest file
- Per the harness, vcf2maf got a decompressed copy while vcf-reformatter paid gzip decompression

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Median of 5 runs, real VEP-annotated files, MAF conversion against [vcf2maf](https://github.com/mskcc/vcf2maf) `--inhibit-vep`:
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/README.md)

> | 12,239 | 1.00 | 0.75s | 1.24s | **1.65x** | | 34,415 | 2.01 | 2.58s | 5.47s | **2.12x** | | 92,216 | 12.05 | 12.48s | 97.79s | **7.84x** |
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/README.md)

> "vcf2maf gets a decompressed copy; we and bcftools read .gz and pay decompression it does not"
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/tests/scripts/validate_release.sh)

> # Annotation density is what actually drives the margin (2026-08-27)
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/tests/scripts/validate_release.sh)

> #[arg(short = 'j', long = "threads", default_value_t = 1)]
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/src/main.rs)

> Both output paths stream: the VCF is read, converted, written and dropped in chunks, so peak memory stays roughly constant as the input grows.
>
> — [github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcb…](https://github.com/flalom/vcf-reformatter/blob/1586c8128ab3d461ec4682b06dcbb00711c92e85/README.md)

</details>
