# Bioinformatics formats and algorithms

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The established C/C++ tools: htslib/samtools, kseq/seqtk, BWA/minimap2, parasail/ksw2, FastANI/Mash, Kraken2.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fasterp (FASTQ preprocessing, against fastp)**](drbh-fasterp.md) | Flag-compatible fastp rewrite with record-identical output: about 3.5-6x faster than fastp on paired-end data at equal worker counts in its published CSV. | A | ✅ Holds up |
| [**grepq (regex filtering of FASTQ files)**](rbfinch-grepq.md) | Rust FASTQ regex filter; on an 874 MB file 15x faster than seqkit grep, 18.6x than ripgrep and about 1800x than grep, 4.4x ripgrep on 104 GB, but no faster than ripgrep on large gzip input. | A | ✅ Holds up |
| [**happy-eval (variant-call benchmarking, against hap.py with vcfeval)**](thomasvangurp-happy-eval-rs.md) | Single-binary replacement for hap.py with vcfeval-style haplotype matching: chr21 benchmarks in 1-3 s instead of 24-142 s, with matching TP/FN counts. | A | ✅ Holds up |
| [**rust-lapper 2 (interval overlap queries)**](sstadick-rust-lapper.md) | A sorted-array interval index whose 2.0 rewrite answers genomic overlap queries 1.4-1.6x faster than COITrees and removes the 1.x worst case on long intervals. | A | ✅ Holds up |
| [**VarDictRust (variant caller, against VarDictJava)**](palakpsheth-vardictrust.md) | Rust port of VarDictJava with byte-identical calls by default: 5.6-30x faster than the Java/R/Perl pipeline on WGS/WES slices, 1.5-2.3x faster than the C++ port on most. | A | ✅ Holds up |
| [**block-aligner (adaptive SIMD sequence alignment)**](daniel-liu-c0deb0t-block-aligner.md) | Adaptive block-based SIMD aligner for sequences and PSSMs; about 9-12x faster than Parasail on proteins in its paper, at the cost of occasional suboptimal scores. | C | ✅ Holds up |
| [**coitrees (cache-oblivious interval trees)**](dcjones-coitrees.md) | Static interval tree in van Emde Boas layout for genomic overlap queries; 22x-56x faster than bedtools and 2x-6x faster than cgranges on its author's BED benchmark. | C | ✅ Holds up |
| [**gb-io.py (GenBank parsing, Python package)**](althonos-gb-io-py.md) | Python bindings to the Rust gb-io GenBank parser; 8.55x faster than Bio.SeqIO.parse and 3.5x faster than Biopython's fastest scanner at extracting CDS features. | C | ✅ Holds up |
| [**perbase (per-base sequencing depth and metrics)**](sstadick-perbase.md) | Rust per-base depth and base-count tool; 3.0x faster than sambamba depth base on a 30x human genome with 32 threads, 2.1x with mate-overlap correction. | C | ✅ Holds up |
| [**polars-bio (genomic interval operations for Python)**](biodatageeks-polars-bio.md) | Genomic interval operations for Polars and pandas on a Rust/DataFusion core, 6.5x to 38x faster than Bioframe in its peer-reviewed benchmark. | C | ✅ Holds up |
| [**RustSASA (solvent accessible surface area)**](maxall41-rustsasa.md) | Rust Shrake-Rupley SASA calculator; 5x faster than FreeSASA and 63x than Biopython on a whole proteome with 8 cores, about 1.8x single-threaded, and tied on a single protein. | C | ✅ Holds up |
| [**skani (average nucleotide identity)**](bluenote-1577-skani.md) | ANI and aligned fraction for genomes and MAGs via sparse k-mer chaining; over 20x faster than FastANI in its Nature Methods paper, and about as fast as Mash on diverse all-to-all runs. | C | ✅ Holds up |
| [**sylph (metagenome profiling)**](bluenote-1577-sylph.md) | Species-level metagenome profiler built on k-mer sketches and a Poisson containment-ANI model; over 50x faster than Kraken2, MetaPhlAn4 and mOTUs3 in its paper, with less memory. | C | ✅ Holds up |
| [**caps-sa**](combine-lab-caps-sa.md) | Rust port of the CaPS-SA parallel suffix-array builder: up to 4x faster than the C++ original on small genomes, a few percent on the human genome. | A | 🟡 Holds up in part |
| [**nanoq (nanopore read QC)**](esteinig-nanoq.md) | Nanopore read filter and summary tool; 12-13x faster than the Python NanoStat/NanoFilt, but level with seqtk and slower than seqkit on small files. | C | 🟡 Holds up in part |
| [**rasusa (random read subsampling)**](mbhall88-rasusa.md) | Random subsampling of FASTQ/FASTA reads (by coverage, bases, count or fraction) and of alignments; as fast as seqtk sample on paired short reads, with coverage-based targets seqtk lacks. | C | 🟡 Holds up in part |
| [**rebop (Gillespie stochastic simulation)**](armavica-rebop.md) | A Gillespie stochastic simulator for chemical reaction networks that ran a 100-simulation benchmark about 8x faster than GillesPy2 and BioNetGen in its authors' 2021 test. | C | 🟡 Holds up in part |
| [**RustQC (RNA-seq QC suite)**](seqeralabs-rustqc.md) | A Rust reimplementation of the nf-core/rnaseq QC tools that produced all outputs for a 186M-read BAM in 15 minutes versus ~15.5 hours of sequential tool time. | C | 🟡 Holds up in part |
| [**hmmer-pure-rs (LLM-assisted Rust translation of HMMER 3.4)**](henriksson-lab-hmmer-pure-rs.md) | LLM-mediated Rust translation of HMMER 3.4 with matching search output; its single-run 1.4-5x speed table is disclaimed by its own authors and does not control thread counts. | D | 🟡 Holds up in part |
