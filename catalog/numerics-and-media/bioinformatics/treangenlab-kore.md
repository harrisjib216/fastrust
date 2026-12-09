# kore (bacterial genome completeness and contamination)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust estimator of bacterial genome completeness and contamination from species core genomes, claimed 2-3x faster than CheckM2/BUSCO without published timings.

| | |
|---|---|
| **Beats** | CheckM/CheckM2 and BUSCO |
| **Claimed result** | nearly 2-3x faster than existing approaches, and more for large batches |
| **Workload** | Estimating completeness and contamination of bacterial assemblies |
| **Metric** | Not stated |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS (Bioconda) |
| **Install** | conda install -c bioconda kore |
| **Links** | [repository](https://github.com/treangenlab/kore) · [benchmark](https://github.com/treangenlab/kore/blob/be59d80d4e9f85660db324d80a90ad48cf7c4561/README.md) |

## Verdict

The README says kore is "nearly 2-3x faster than existing approaches" and positions it as a stand-in for BUSCO/CheckM/CheckM2, but gives no timings, datasets, thread counts or hardware, and the paper it refers to is not linked. A core-genome alignment approach avoiding gene calling could plausibly be faster, but the figure is unsupported on the page.

**Why tier D:** A single directional sentence in the README with no measurements.

## Use it when

- Your genomes belong to species with core genomes in kore's database

## Skip it when

- Rare or novel species: the authors recommend CheckM2 there
- You need a documented speed advantage

## How it is fast

Aligns the species' core genome DNA directly to the assembly instead of calling and searching genes, so there is no annotation step.

## What it costs

- Needs a species core-genome database

## Problems with the evidence

- No benchmark data on the page
- Species coverage limited to the prebuilt database

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> It is pretty much a stand-in replacement for BUSCO/CheckM/CheckM2.
>
> — [github.com/treangenlab/kore/blob/be59d80d4e9f85660db324d80a90ad48cf…](https://github.com/treangenlab/kore/blob/be59d80d4e9f85660db324d80a90ad48cf7c4561/README.md)

> 2. **Speed** -- *kore* is nearly 2-3x faster than existing approaches, and more if you run large batches of genomes altogether.
>
> — [github.com/treangenlab/kore/blob/be59d80d4e9f85660db324d80a90ad48cf…](https://github.com/treangenlab/kore/blob/be59d80d4e9f85660db324d80a90ad48cf7c4561/README.md)

</details>
