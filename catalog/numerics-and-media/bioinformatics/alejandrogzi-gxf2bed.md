# gxf2bed (GTF/GFF3 to BED converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> GTF/GFF3-to-BED converter claiming 2-3x (GTF) and 5x (GFF3) over UCSC/BEDOPS tools, from a chart of an older version.

| | |
|---|---|
| **Beats** | The usual GTF/GFF-to-BED converters: UCSC gtfToGenePred/gffToGenePred \| genePredToBed, BEDOPS gtf2bed, ea-utils gtf2bed.pl and the Signal & Brown gtf2bed.py |
| **Claimed result** | GENCODE v.44 (~250,000 transcripts): gxf2bed about 3.5s; 'at least x2-3 times' faster than other tools on GTF and 'x5 times' on GFF3 (competitor times only in a chart) |
| **Workload** | Converting the human GRCh38 GENCODE v44 annotation (~250,000 transcripts) from GTF and from GFF3 to BED, mean of 5 runs |
| **Metric** | wall time |
| **Last commit** | 2026-06-16 |
| **Platforms** | Linux, macOS (cargo, conda, Docker) |
| **Install** | cargo install gxf2bed |
| **Links** | [repository](https://github.com/alejandrogzi/gxf2bed) · [documentation](https://docs.rs/gxf2bed) · [benchmark](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md) |

## Verdict

The comparison against UCSC, BEDOPS, ea-utils and a Python script is published only as a chart, with a text summary of 'at least x2-3 times' faster for GTF and 'x5' for GFF3 and gxf2bed at about 3.5 s. The README warns the data is for version 0.2 and that later versions are 'a bit slower' after algorithmic changes, so the current release's margin is unknown.

**Why tier D:** First-party; competitor timings are in an image only, with no machine, versions or date, and they describe an older release.

## Use it when

- Converting large gene annotations to BED12 in pipelines (Nextflow module provided)

## Skip it when

- You need a documented, current speed figure

## How it is fast

Parses the annotation in one pass with parallel per-transcript grouping in Rust, and reads GFF3 directly instead of chaining a GFF-to-GTF converter into a GTF-to-BED one.

## Problems with the evidence

- Data from version 0.2; README says later versions are slower
- Competitor numbers only in an image
- No hardware or tool versions

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> > The data in this benchmark corresponds to version 0.2.* and below. Versions >0.3 are  > a bit slower than the previous versions due to algorithmic changes.
>
> — [github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b…](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md)

> I took 4 GTF/GFF-to-BED converters and ran them with the current GRCh38 GENCODE annotation (v.44), that has ~250,000 transcripts [the values showed here are the mean of 5 consecutive runs].
>
> — [github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b…](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md)

> Even using a combination of different number of threads, times were practically the same 3.5s +/- 0.4s and the differences were maintained.
>
> — [github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b…](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md)

> This tool could save you at least x2-3 times the time you used to spend using other tools to convert GTF files and x5 times if you want to convert GFF3 files!
>
> — [github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b…](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md)

> - UCSC's utils: `gtfToGenePred | genePredToBed` & `gffToGenePred | genePredToBed`
>
> — [github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b…](https://github.com/alejandrogzi/gxf2bed/blob/24b8ffe1a101624d90a76855cb733b781e6f72bc/README.md)

</details>
