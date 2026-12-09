# CrossCell (Rust converter between Seurat RDS and AnnData H5AD single-cell files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python and R bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust RDS/H5AD single-cell converter: 2.5-4.9x median speedups over Zellkonverter, anndataR and others, narrowing to 1.1-1.7x on large files.

| | |
|---|---|
| **Beats** | Zellkonverter 1.20.1 (Bioconductor's basilisk R-to-Python bridge), the scverse anndataR 1.0.1, convert2anndata 0.2.0 and easySCF, converting the same RDS and H5AD files |
| **Claimed result** | RDS→H5AD medians: 3.5 × over Zellkonverter, 2.5 × over anndataR, 4.9 × over convert2anndata, 3.6 × over easySCF; H5AD→RDS vs Zellkonverter median 2.2 × (range 1.1–26.8 ×), narrowing to 1.1–1.7 × at 15,000+ cells; 37–61% memory savings |
| **Workload** | Bidirectional conversion of 55 standard single-cell datasets (Seurat RDS and AnnData H5AD, 1,438 to about 74,000 cells), plus 13 CELLxGENE datasets up to 1.67 million cells for scalability. |
| **Metric** | time (median conversion time ratio) and peak memory |
| **Hardware** | 16 GB RAM machine for standard tests, 128 GB RAM server for large-scale tests (CPU not stated) |
| **OS** | Linux (Docker) |
| **Toolchain** | CrossCell 0.1.0, Zellkonverter 1.20.1, anndataR 1.0.1, convert2anndata 0.2.0, easySCFpy 0.2.5 / easySCFr 0.2.2.7 |
| **Measured** | 2026 |
| **Last commit** | 2026-06-12 |
| **Platforms** | Linux x86_64, macOS arm64 binaries; PyPI and r-universe packages |
| **Install** | pip install crosscell (or a release binary, or install.packages from r-universe) |
| **Links** | [repository](https://github.com/biodancerwangzhi/crosscell) · [documentation](https://github.com/biodancerwangzhi/crosscell/tree/af3ea574ce38d6df515a82a3548b640856bff3df/docs) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML) |

## Verdict

The BMC Genomics benchmark ran five converters on 68 datasets in version-locked Docker containers (three runs, median). In the RDS-to-H5AD direction, the only one where the other tools worked, CrossCell's median speedups were 3.5x over Zellkonverter, 2.5x over anndataR, 4.9x over convert2anndata and 3.6x over easySCF. It also used 37–61% less memory and was the only tool to convert all 55 standard datasets. For H5AD to RDS, only Zellkonverter with a workaround could be compared: median 2.2x, up to 27x on datasets with few genes but only 1.1–1.7x on datasets of 15,000 cells or more. The authors say the advantage there comes mainly from avoiding Python and R start-up overhead. The speedups hold, but they are modest on large files, and the benchmark comes from CrossCell's own developers.

**Why tier C:** First-party (the tool was introduced alongside the benchmark). The containerized benchmark suite and tool versions are published, but the only hardware detail given is RAM.

## Use it when

- Moving many Seurat objects to H5AD (or back) for Scanpy, CELLxGENE or foundation models
- H5AD to RDS, where the R-based converters failed in the benchmark

## Skip it when

- One-off conversion of a large dataset inside an existing R session, where the speed gain is about 1.1-1.7x

## How it is fast

It parses R's RDS serialization natively in Rust and links the HDF5 C library statically, so a conversion starts no R or Python interpreter and crosses no reticulate or basilisk boundary; sparse matrices are converted with in-place CSR/CSC routines.

## What it costs

- Writes uncompressed HDF5 by default, so round-tripped H5AD files are larger than the originals

## Problems with the evidence

- Benchmark designed by the tool's authors
- Only RAM is stated for hardware
- Large-file gains are small; most of the advantage is start-up overhead

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> achieves 100% success across all 55 standard datasets, delivers 2.5–4.9 × speedups and 37–61% memory savings over competing tools, and successfully converts 13 CELLxGENE datasets up to 1.67 million cells.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> Compared with competing tools, CrossCell achieved significant speed advantages: median 3.5 × speedup over Zellkonverter (IQR 2.4–8.8,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> = 42), median 2.5 × over anndataR (IQR 1.9–4.6,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> = 42), median 4.9 × over convert2anndata (IQR 3.7–10.7,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> = 19), and median 3.6 × over easySCF (IQR 2.6–5.9,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> CrossCell achieved a median 2.2 × speedup (range 1.1–26.8 ×, Wilcoxon
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> The speedup was most pronounced on low-complexity datasets (up to 27 × for datasets with few genes), narrowing to 1.1–1.7 × on larger datasets (≥ 15,000 cells), indicating that core algorithmic efficiency converges at scale and CrossCell’s advantage primarily derives from lower startup overhead (no Python environment initialization required).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> All tests were executed in version-locked Docker containers, with each test run three times and the median reported. Standard tests used a 16 GB RAM machine; large-scale tests used a 128 GB RAM server (see Methods and Data availability).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> We evaluated five actively maintained tools covering the major technical approaches: Zellkonverter v1.20.1 (R-to-Python bridge via basilisk), anndataR v1.0.1 (native R via hdf5r), convert2anndata v0.2.0 (R-to-Python bridge via reticulate), easySCF (easySCFpy v0.2.5 + easySCFr v0.2.2.7, custom HDF5 intermediate format), and CrossCell v0.1.0 (native Rust).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> Zellkonverter, anndataR, and easySCF each achieved 76.4% (42/55) — all three succeeded on all 42 RDS-to-H5AD conversions but failed on all 13 H5AD-to-RDS conversions.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13678953/fullTextXML)

> High-performance bidirectional converter between AnnData (`.h5ad`) and Seurat (`.rds`) for single-cell transcriptomics data, written in Rust.
>
> — [github.com/biodancerwangzhi/crosscell/blob/af3ea574ce38d6df515a82a3…](https://github.com/biodancerwangzhi/crosscell/blob/af3ea574ce38d6df515a82a3548b640856bff3df/readme.md)

</details>
