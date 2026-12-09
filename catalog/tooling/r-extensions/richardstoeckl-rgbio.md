# rgbio (GenBank file I/O for R on the gb-io crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> GenBank reading and writing for R on the gb-io crate; 25-30x faster than geneviewer and 38-45x faster than Bioconductor's retired genbankr on 17 archaeal genomes.

| | |
|---|---|
| **Beats** | genbankr::readGenBank (Bioconductor) and geneviewer::read_gbk |
| **Claimed result** | README: '~25x-45x faster than other packages'. 17 GenBank files, median ms: rgbio tidy 42.2 (45.3x), bioconductor 50.1 (38.2x), base 42.1 (45.4x); geneviewer::read_gbk 1261.0 (1.5x); genbankr::readGenBank 1912.1 (baseline). Against geneviewer: about 25-30x (derived from page data) |
| **Workload** | Read each of 17 RefSeq type-strain assemblies of the archaeal order Methanococcales in GenBank format once per reader with bench::mark (iterations = 1), in rgbio's tidy, Bioconductor and base output formats. |
| **Metric** | median wall time per file |
| **Hardware** | Apple Silicon Mac (aarch64; model not stated) |
| **OS** | macOS 15.7.7 |
| **Toolchain** | R 4.2.3; rgbio 0.4.0, geneviewer 0.1.11, genbankr 1.26.0 |
| **Measured** | 2026-05-27 |
| **Last commit** | 2026-05-27 |
| **Platforms** | R package; r-universe binaries for Windows, macOS and Linux |
| **Install** | install.packages("rgbio", repos = c("https://richardstoeckl.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/richardstoeckl/rgbio) · [documentation](https://richardstoeckl.github.io/rgbio/) · [benchmark](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd) |

## Verdict

On 17 real archaeal GenBank assemblies from NCBI, rgbio's reader has a median of 42.1-50.1 ms per file depending on output format, against 1,261.0 ms for geneviewer (about 25-30x) and 1,912.1 ms for genbankr (38-45x), which matches the README's '~25x-45x'. The baseline that gives the 45x headline, genbankr, has been dropped from Bioconductor (last available for R 4.2), which is why the benchmark ran on R 4.2.3; geneviewer, the maintained alternative, is the fairer comparison at about 25-30x (derived from page data).

**Why tier C:** First-party; the vignette contains the full benchmark code, the NCBI download command and session info (R 4.2.3, macOS 15.7.7, aarch64, package versions), but the CPU model isn't named and each file is timed once.

## Use it when

- Reading many GenBank files (genome collections, pangenomes) into R data frames or Bioconductor objects
- You need a GenBank reader on current R, where genbankr is no longer available

## Skip it when

- You read the odd small GenBank record interactively, where any reader is fast enough

## How it is fast

Files are parsed by the Rust gb-io crate and features, sequences and metadata are handed to R as columns in one pass. genbankr and geneviewer parse the flat-file format mostly in R code.

## What it costs

- Not on CRAN or Bioconductor; installed from r-universe or built with a Rust toolchain

## Problems with the evidence

- The 45x headline is against genbankr, which is only installable up to Bioconductor 3.16 (R 4.2)
- Each file was timed once; CPU model not stated
- read.gb is loaded in the benchmark but not timed

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> *(~25x-45x faster than other packages in my benchmarks)*
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/README.md)

> Performance comparison reading 17 real-world GenBank files (rgbio v0.4.0):
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/README.md)

> |rgbio::read_gbk(format = 'tidy')                           |45.3x            |             42.2|
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> |rgbio::read_gbk(format = 'bioconductor')                   |38.2x            |             50.1|
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> |rgbio::read_gbk(format = 'base')                           |45.4x            |             42.1|
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> |geneviewer::read_gbk()                                     |1.5x             |           1261.0|
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> |genbankr::readGenBank()                                    |baseline         |           1912.1|
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> library(genbankr)   # Traditional Bioconductor GenBank reader. Only available up to Bioconductor version: 3.16 ≙ R version 4.2
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> #> R version 4.2.3 (2023-03-15) #> Platform: aarch64-apple-darwin20 (64-bit) #> Running under: macOS 15.7.7
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> #> [1] genbankr_1.26.0   geneviewer_0.1.11 read.gb_2.2       rgbio_0.4.0
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

> iterations = 1,
>
> — [github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274…](https://github.com/richardstoeckl/rgbio/blob/b96a0a9f89d571692fe9e1388d2274c03f19b49d/vignettes/benchmarks.Rmd)

</details>
