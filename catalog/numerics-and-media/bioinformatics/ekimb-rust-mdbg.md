# rust-mdbg (minimizer-space de Bruijn graph assembler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> HiFi assembler working on minimizers instead of bases; assembled a human genome in about 10 minutes against 58 hours for 2021 hifiasm, with far lower contiguity.

| | |
|---|---|
| **Beats** | HiFi genome assemblers hifiasm (commit 8cb131d), Peregrine and HiCanu as of 2021 |
| **Claimed result** | Human HG002 HiFi (~50x), 8 threads: rust-mdbg 10 min 23 s and 10 GB vs Peregrine 14 h 8 min and 188 GB vs hifiasm 58 h 41min and 195 GB; paper: 81x faster with 18× less memory than Peregrine, 338× faster with 19× lower memory than hifiasm. D. melanogaster 100x HiFi: 1 min 9 s vs 5 h 17min for hifiasm and 7 h 43min for HiCanu. NG50 16.1 Mbp vs 88.0 Mbp for hifiasm. |
| **Workload** | De novo assembly of PacBio HiFi reads (D. melanogaster 100x, simulated perfect reads, human HG002 ~50x), homopolymer-compressed, evaluated with QUAST. |
| **Metric** | time |
| **Hardware** | Xeon 2.60 GHz CPU, 8 threads |
| **Measured** | 2021 |
| **Last commit** | 2024-09-19 |
| **Platforms** | Linux and macOS |
| **Install** | conda install -c bioconda rust-mdbg, or cargo build --release |
| **Links** | [repository](https://github.com/ekimb/rust-mdbg) · [benchmark](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/) |

## Verdict

In the 2021 Cell Systems paper, rust-mdbg assembled 50x human HiFi reads in 10 min 23 s on 8 threads against 14 h 8 min for Peregrine and 58 h 41 min for hifiasm (81x and 338x), with 10 GB vs 188-195 GB of memory. But the assembly is not comparable output: NG50 was 16.1 Mbp against 88.0 Mbp for hifiasm, reads were homopolymer-compressed, and the README says it trails hifiasm and HiCanu in contiguity. The baselines are five-year-old versions, so it is a fast draft assembler rather than a faster drop-in.

**Why tier C:** Peer-reviewed first-party paper with tool versions and parameters, but hardware is only 'a Xeon 2.60 GHz CPU', no Rust toolchain or flags are given, the timings are single runs, and they date from 2021.

## Use it when

- You need a quick draft assembly or QC of HiFi data on a laptop-class machine
- You assemble HiFi metagenomes for fast exploration where contiguity matters less

## Skip it when

- You need a finished, contiguous or haplotype-resolved assembly: use hifiasm
- Your reads are Nanopore: the error rate is too high for it

## How it is fast

Reads, the assembly graph and the assembly are all represented as ordered lists of minimizers rather than nucleotide strings, so the de Bruijn graph over k-min-mers is tiny (about 12 million nodes for a human genome) and fits in about 10 GB; a separate step converts the result back to bases.

## What it costs

- Lower contiguity and completeness than hifiasm and HiCanu
- Needs at least 40-50x coverage of accurate reads

## Problems with the evidence

- 2021 benchmark against 2021 versions of hifiasm, Peregrine and HiCanu; hifiasm has been heavily optimized since
- NG50 5.5x lower than hifiasm on human (derived from page data); no polishing
- Reads and assemblies were homopolymer-compressed, so outputs are not directly comparable with other assemblers
- The paper's timings leave out base-space conversion and graph simplification (under 15% of CPU time)
- No commits since September 2024

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Human real HiFi reads Tool Peregrine HiCanu Hifiasm Rust-mdbg Peregrine HiCanu Hifiasm Rust-mdbg Peregrine Hifiasm Rust-mdbg Time 40 min 11s 7 h 43min 5 h 17min 1 min 9 s 23 min 31 s 8 h 12 min 19 h 38 min 21 s 14 h 8 min 58 h 41min 10 min 23 s Memory 12 GB 12 GB 21 GB 1.5 GB 16 GB 18 GB 51 GB <1 GB 188 GB 195 GB 10 GB
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> rust-mdbg performed assembly 81x faster with 18× less memory usage than Peregrine, at the cost of a 22% lower contiguity and 1.5% lower completeness.
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> Compared with hifiasm, rust-mdbg performed 338× faster with 19× lower memory, resulting in a less contiguous assembly (NG50 of 16.1 Mbp versus 88.0 Mbp for hifiasm) and 1.3% higher completeness.
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> Assemblies were all run using 8 threads on a Xeon 2.60 GHz CPU.
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> We did not report the running time of the base-space conversion step and graph simplifications, as they are under 15% of the running CPU time and run on a single thread
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> hifiasm (commit 8cb131d) with parameters -l0 -f0
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> All assemblies were homopolymer compressed. Wall-clock time is reported for 8 threads.
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> Cell Syst. 2021 Sep 14;12(10):958–968.e6.
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> `rust-mdbg` is fast because it operates in *minimizer-space*, meaning that the reads, the assembly graph, and the final assembly, are all represented as ordered lists of minimizers, instead of strings of nucleotides.
>
> — [github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488…](https://github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488498b7/README.md)

> `rust-mdbg` gives good-quality results but still of lower contiguity and completeness than state-of-the-art assemblers such as [`HiCanu`](https://github.com/marbl/canu) and [`hifiasm`](https://github.com/chhylp123/hifiasm).
>
> — [github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488…](https://github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488498b7/README.md)

> Cannot assemble Nanopore data due to its higher error rate
>
> — [github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488…](https://github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488498b7/README.md)

> `rust-mdbg` performs best with at least 40x to 50x of coverage.
>
> — [github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488…](https://github.com/ekimb/rust-mdbg/blob/077083d4890e8570b642eff9b3e2c0aa488498b7/README.md)

> the initial unsimplified mdBG for the Human assembly only had ~12 million k -min-mers
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> HiFi reads for human (HG002) at ~ 50× coverage
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

> D. mel 100x real HiFi reads D. mel 50x simulated perfect reads Human real HiFi reads
>
> — [pmc.ncbi.nlm.nih.gov/articles/PMC8562525/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8562525/)

</details>
