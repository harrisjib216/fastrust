# Bioinformatics formats and algorithms

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The established C/C++ tools: htslib/samtools, kseq/seqtk, BWA/minimap2, parasail/ksw2, FastANI/Mash, Kraken2.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**block-aligner (adaptive SIMD sequence alignment)**](daniel-liu-c0deb0t-block-aligner.md) | Adaptive block-based SIMD aligner for sequences and PSSMs; about 9-12x faster than Parasail on proteins in its paper, at the cost of occasional suboptimal scores. | C | ✅ Holds up |
| [**skani (average nucleotide identity)**](bluenote-1577-skani.md) | ANI and aligned fraction for genomes and MAGs via sparse k-mer chaining; over 20x faster than FastANI in its Nature Methods paper, and about as fast as Mash on diverse all-to-all runs. | C | ✅ Holds up |
| [**sylph (metagenome profiling)**](bluenote-1577-sylph.md) | Species-level metagenome profiler built on k-mer sketches and a Poisson containment-ANI model; over 50x faster than Kraken2, MetaPhlAn4 and mOTUs3 in its paper, with less memory. | C | ✅ Holds up |
| [**rasusa (random read subsampling)**](mbhall88-rasusa.md) | Random subsampling of FASTQ/FASTA reads (by coverage, bases, count or fraction) and of alignments; as fast as seqtk sample on paired short reads, with coverage-based targets seqtk lacks. | C | 🟡 Holds up in part |
