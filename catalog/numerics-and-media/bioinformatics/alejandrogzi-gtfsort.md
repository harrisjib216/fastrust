# gtfsort (chr/pos/feature GTF/GFF sorter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust GTF/GFF sorter with gene -> transcript -> feature order: 9.6x faster than gff3sort and far faster than AGAT, but no faster than GNU sort.

| | |
|---|---|
| **Beats** | gff3sort (Perl) and AGAT agat_convert_sp_gxf2gxf.pl (Perl), the sorters that order features within genes; GNU sort for plain coordinate sorting |
| **Claimed result** | GRCh38 Ensembl 110 GTF: 1.71 seconds vs gff3sort 16.3970 seconds (9.6x, derived from page data) and AGAT approximately 900 seconds; about as fast as GNU sort; a 1.9 GB GTF sorted in 3 seconds |
| **Workload** | Sorting Ensembl release 110 GTF files (GRCh38 human, plus eight other reference species and 306 Ensembl animal GTFs) by chromosome, position and feature. |
| **Metric** | wall time (mean of ten runs) and memory |
| **Hardware** | AMD Ryzen 7 5700X, 128 GB RAM |
| **Measured** | 2023 |
| **Last commit** | 2026-08-08 |
| **Platforms** | Linux, macOS (cargo, Bioconda); Python bindings |
| **Install** | cargo install gtfsort (or conda install gtfsort -c bioconda) |
| **Links** | [repository](https://github.com/alejandrogzi/gtfsort) · [documentation](https://doi.org/10.1101/2023.10.21.563454) · [benchmark](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md) |

## Verdict

The preprint says gtfsort outperforms existing software, but in the README's own comparison GNU sort was as fast ('the shortest computation time along with the GNU software'); gtfsort's advantage there is a correct chromosome/position/feature order, not speed. Against the feature-aware Perl sorters the gain is real: 1.71 s vs 16.3970 s for gff3sort (9.6x) and about 900 s for AGAT on the GRCh38 Ensembl 110 GTF, though AGAT also validates and repairs lines, and the README says gff3sort's feature ordering failed. The figures date from the 2023 preprint and an early release.

**Why tier C:** First-party; the CPU, RAM and averaging over ten runs are stated, but not the gtfsort version, toolchain or exact commands, and the per-species comparison is a chart.

## Use it when

- You need GTF features in gene/transcript/exon order for downstream tools or readability
- Replacing gff3sort or AGAT sorting steps in pipelines

## Skip it when

- Plain coordinate order is enough: GNU sort is about as fast
- You need AGAT's validation and repair of malformed lines

## How it is fast

Reads the file once into per-chromosome indexes keyed by a lexicographic gene/transcript/feature order and writes them out, instead of the Perl tools' topological sorts over parsed feature graphs.

## Problems with the evidence

- 2023 figures from an early release
- Comparison partly in a chart
- AGAT does more work than sorting

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> This paper presents gtfsort, a tool written in Rust, which efficiently sorts GTF files, outperforming existing software.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR747591%…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR747591%20AND%20SRC:PPR&format=json&resultType=core)

> Among the software tested, gtfsort emerged as the fastest, with a processing time of **1.71 seconds**, followed by gff3sort at 16.3970 seconds, and AGAT, which required approximately 900 seconds to complete the sorting operation.
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

> the GRCh38 *Homo sapiens* GTF file from the latest Ensembl release (110 release)
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

> In this comparative analysis, gtfsort demonstrated remarkable efficiency, producing the shortest computation time along with the GNU software (in both single and multi-core modes).
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

> This tool is able to sort a 1.9 GB GTF file (*Cyprinus carpio carpio*) in 3 seconds with high accuracy using less than 1 GB of RAM
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

> The notorious difference with the extensive computation time of AGAT is due to the fact that `agat_convert_sp_gxf2gxf.pl` does not only sort a GTF file but inspects some controversial lines and fixes/adds corrected/missing lines.
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

> All benchmark assessments were conducted on an AMD Ryzen 7 5700X with 128 GB of RAM.
>
> — [github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb1981…](https://github.com/alejandrogzi/gtfsort/blob/32a3b4b2c4c4983efb9e4e86cb198179be645c53/README.md)

</details>
