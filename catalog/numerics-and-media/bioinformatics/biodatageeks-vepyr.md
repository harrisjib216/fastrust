# vepyr (Ensembl VEP reimplementation for Polars/Arrow)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust/DataFusion VEP reimplementation with identical VCF records: 87-130x faster than Ensembl VEP on Linux at matched process counts, 99-166x on an M3 Max.

| | |
|---|---|
| **Beats** | Ensembl VEP 116.0 (Perl) with the same merged cache, --everything --hgvs, run with --fork to match process counts |
| **Claimed result** | HG002 GRCh38, 4,096,123 variants: Linux Ryzen 9 5950X 302.1 s vs 10:53:12 single-process (130×), 78.6 s vs 1:54:18 at 8 processes (87×); Apple M3 Max 190.3 s vs 8:45:41 (166×), 54.1 s vs 1:29:32 (99×) |
| **Workload** | Annotating normalized HG002 GRCh38 chromosomes 1-22 (4,096,123 variants) with the release-116 merged cache, --everything --hgvs and a FASTA, writing plain VCF. |
| **Metric** | whole-process wall time (vepyr median of 3; VEP one run) |
| **Hardware** | AMD Ryzen 9 5950X (Linux); Apple M3 Max (macOS) |
| **OS** | Linux; macOS |
| **Toolchain** | vepyr 0.11.0; Ensembl VEP 116.0 Docker image |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux, macOS, Windows (PyPI wheels, Bioconda, nf-core module) |
| **Install** | pip install vepyr (or conda install -c conda-forge -c bioconda vepyr) |
| **Links** | [repository](https://github.com/biodatageeks/vepyr) · [documentation](https://doi.org/10.64898/2026.11.29.769998) · [benchmark](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md) |

## Verdict

On the whole HG002 genome (4.1M variants) with --everything --hgvs, vepyr 0.11.0 took 302.1 s against 10:53:12 for single-process VEP 116.0 on a Ryzen 9 5950X (130x) and 78.6 s against 1:54:18 with eight processes each (87x); on an M3 Max 190.3 s vs 8:45:41 (166x) and 54.1 s vs 1:29:32 (99x). The runs are paired by process count and the VCF record lines were identical to VEP's, so the comparison is fair. VEP ran in Docker (a VM on macOS) once per setting, and vepyr reads its own Parquet conversion of the VEP cache, built once beforehand; the abstract's 'substantially faster than fastVEP and vep-rs' has no figures.

**Why tier A:** First-party, but versions, machines, flags, process pairing, input and repetition are stated and the run logs and commands are in the repository.

## Use it when

- Annotating WGS VCFs with VEP-identical output from Python or nf-core
- Interactive annotation as a Polars LazyFrame restricted to the regions and columns you query

## Skip it when

- You need VEP plugins or options outside vepyr's supported scope

## How it is fast

Annotates through Apache DataFusion over an indexed Parquet copy of the VEP cache, reading only the cache pages for the input positions, with a worker pool over grid-aligned contig runs.

## Problems with the evidence

- First-party benchmark
- VEP run in Docker once per setting
- Requires the converted Parquet cache (one-time build or download)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> With eight workers and the merged cache on macOS, vepyr annotated HG002 in 54.1 s, 99 times faster than VEP with eight processes and substantially faster than fastVEP and vep-rs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1382806…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1382806%20AND%20SRC:PPR&format=json&resultType=core)

> normalized HG002 GRCh38 input (chromosomes 1-22, 4,096,123 variants) with the
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> VEP 116.0 ran in its Docker image, once per setting; vepyr ran on the host, three times per setting, and the table gives the median.
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | **Linux, AMD Ryzen 9 5950X** | | | |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | 1 | no fork, 10:53:12 | `workers=1`, 302.1 s | 130× |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | 8 | `--fork 7`, 1:54:18 | `workers=8`, 78.6 s | 87× |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | **macOS, Apple M3 Max** | | | |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | 1 | no fork, 8:45:41 | `workers=1`, 190.3 s | 166× |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> | 8 | `--fork 7`, 1:29:32 | `workers=8`, 54.1 s | 99× |
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

> For this input the VCF record lines written by vepyr 0.11.0 equal those of VEP 116.0 on every chromosome
>
> — [github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fb…](https://github.com/biodatageeks/vepyr/blob/74d3de36de6739a77297f3b23aa4e3fbf205a021/docs/performance.md)

</details>
