# Gravlax (annotation-independent molecular archive for single-cell RNA-seq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust archive of single-cell molecules that requantifies under a new annotation 34-82x faster than re-running STARsolo, because the alignment is already done.

| | |
|---|---|
| **Beats** | STARsolo (C++), re-run to requantify a 10x dataset under a new annotation |
| **Claimed result** | Replay of an existing archive is 34– 82× faster than STARsolo at matched thread budgets (alignment done once beforehand, not counted); output within 0.24–0.75% of normalized UMI mass; archives 9.0–12.7× smaller than tag-preserving CRAM |
| **Workload** | Producing Gene/GeneFull/Velocyto count matrices for four human 10x 3' datasets under a new GENCODE annotation. |
| **Metric** | wall time at matched thread counts |
| **Measured** | 2026 |
| **Last commit** | 2026-10-07 |
| **Platforms** | Linux, macOS (Bioconda); Python client |
| **Install** | conda install -c bioconda gravlax |
| **Links** | [repository](https://github.com/COMBINE-lab/gravlax) · [documentation](https://doi.org/10.64898/2026.09.18.752708) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1324266%20AND%20SRC:PPR&format=json&resultType=core) |

## Verdict

The 34-82x is replay of an existing Gravlax archive against an annotation-aware STARsolo run at the same thread budget. The archive is built from alignments made beforehand, so the expensive alignment is done once and excluded from the ratio, much like timing queries against a prebuilt index. For the requantification use case that is the real saving, but it is not a faster STARsolo. The replayed matrices also differ from STARsolo's by 0.24-0.75% of UMI mass (the README says 0.22-0.45%). Abstract and README figures only; no machine is given.

**Why tier C:** First-party preprint abstract and README; no machine, versions or per-dataset times are given there.

## Use it when

- Moving single-cell datasets or cohorts to a new GENCODE release
- Cohort splice-junction queries without keeping BAMs online

## Skip it when

- A single first-pass quantification: you still need the alignment step

## How it is fast

Stores only the molecule relations that counting uses (placements, splice geometry, barcodes, UMIs) in a seekable archive, so requantification reads compact chunks instead of re-aligning reads.

## What it costs

- Counts differ slightly from direct STARsolo quantification

## Problems with the evidence

- Archive creation (alignment) excluded from the ratio
- Small deviations from STARsolo counts
- Abstract/README figures only

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Count matrices replayed from an archive deviate from direct  STARsolo quantification by 0.24–0.75% of normalized UMI mass, whereas changing GENCODE v32 to v49 moves 2.12–4.64%, and quantification replay is 34– 82× faster than  STARsolo at matched thread budgets.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1324266…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1324266%20AND%20SRC:PPR&format=json&resultType=core)

> gravlax archives require 11–18 bits per read and are 9.0–12.7× smaller than tag-preserving CRAM.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1324266…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1324266%20AND%20SRC:PPR&format=json&resultType=core)

> 1. **Align once, without an annotation.** Reads are aligned to the genome and barcodes are corrected once.
>
> — [github.com/COMBINE-lab/gravlax/blob/58c383c9cab1f2a1197f02b7c97b4f0…](https://github.com/COMBINE-lab/gravlax/blob/58c383c9cab1f2a1197f02b7c97b4f070b637032/README.md)

> Replay takes seconds: 34 to 82 times faster than an annotation-aware STARsolo run at the same thread budget, and within 0.22 to 0.45% of UMI mass of it.
>
> — [github.com/COMBINE-lab/gravlax/blob/58c383c9cab1f2a1197f02b7c97b4f0…](https://github.com/COMBINE-lab/gravlax/blob/58c383c9cab1f2a1197f02b7c97b4f070b637032/README.md)

</details>
