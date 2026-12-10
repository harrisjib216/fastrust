# skani (average nucleotide identity)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> ANI and aligned fraction for genomes and MAGs via sparse k-mer chaining; over 20x faster than FastANI in its Nature Methods paper, and about as fast as Mash on diverse all-to-all runs.

| | |
|---|---|
| **Beats** | FastANI (C++) for average nucleotide identity, with Mash (C++) for sketch-based distance and ANIm/OrthoANIu (alignment-based) alongside |
| **Claimed result** | vs FastANI: >20× faster (abstract), >20 times for querying an E. coli genome, >50 times for computing an all-to-all distance matrix; >500 times faster than ANIm; >2.5 times faster than Mash for indexing and about as fast as Mash for all-to-all on 4,233 genomes. README: about 40-50x faster than FastANI; v0.4.0 is ~2x faster and uses ~30% less memory than earlier versions. |
| **Workload** | ANI computation on metagenome-assembled genomes and isolate genomes: querying E. coli K12 against an E. coli collection and against GTDB R207 (>65,000 genomes), all-to-all on refseq-rc (4,233 genomes) and species-level MAG bins (Pasolli et al.); wall time with 50 threads. |
| **Metric** | time |
| **Hardware** | Intel Xeon at 3.10 GHz, 64 cores, 240 GB RAM (Google Cloud instance with persistent SSD); 50 threads |
| **Toolchain** | skani v0.1.x (v0.1.4 deposited); rustc and flags not stated |
| **Measured** | 2023-09-21 |
| **Last commit** | 2026-10-14 |
| **Platforms** | Linux and macOS through bioconda; builds from source with Cargo |
| **Install** | conda install -c bioconda skani (or cargo install skani) |
| **Links** | [repository](https://github.com/bluenote-1577/skani) · [documentation](https://docs.rs/skani) · [benchmark](https://www.nature.com/articles/s41592-023-02018-3) |

## Verdict

The peer-reviewed paper reports skani over 20x faster than FastANI when querying, over 50x faster for an all-to-all distance matrix and over 500x faster than ANIm, at similar or better accuracy on incomplete MAGs; it matches Mash's speed on diverse all-to-all runs rather than beating it. The README's 40-50x is consistent with the paper, and v0.4.0 claims another 2x over the published version.

**Why tier C:** First-party, peer-reviewed (Nature Methods 2023). Hardware and thread count are stated and reproduction scripts are public (skani-test), but the text gives only lower bounds (>20x, >50x) with exact times in figures and supplements, and no rustc version or build flags.

## Use it when

- You compute ANI for many genomes or MAGs, especially fragmented or incomplete ones where Mash underestimates ANI
- You search genomes against a large preprocessed database (GTDB-scale) and need aligned fraction as well as ANI
- You build species-level clusters from thousands of genomes

## Skip it when

- You need ANI below about 80%: skani targets the >82% range, while FastANI outputs a slightly wider range
- Disk for indexes is tight: skani's index files are larger than pure sketches
- You only need rough Mash distances on complete genomes, where Mash is about as fast and smaller

## How it is fast

Instead of mapping every fragment like FastANI, skani keeps about one in c k-mers (c = 125 by default, via FracMinHash) as seeds and chains them to find orthologous regions without base-level alignment, then debiases the ANI estimate with a trained regression. A marker k-mer filter with an inverted index skips unrelated genome pairs before chaining. The speed is algorithmic, with multithreading on top.

## What it costs

- Larger index files than sketching methods such as Mash
- Accurate for ANI above roughly 80%; FastANI covers a slightly wider ANI range
- Sketch formats change between minor versions (v0.4.0 cannot write sketches v0.3 reads)

## Problems with the evidence

- First-party benchmarks by the skani authors; the text states lower bounds and the exact times are in Fig. 2b and supplementary figures
- FastANI indexing and query times were estimated from its output, and FastANI was left out of the GTDB and refseq-rc timings
- All runs used 50 threads on one 64-core cloud machine; per-core speed is in Supplementary Fig. 8 rather than the text
- Measured with skani v0.1.x in 2023; v0.3.0 traded ~5-10% speed for memory and v0.4.0 claims ~2x faster, neither with a published comparison against FastANI
- An independent 2024 Bioinformatics paper by the authors of HyperGen, a competing sketching tool, timed a single-query search of the GTDB MAGs database on a 16-thread i7-11700K with 64 GB of RAM: skani built its index in 149.6 s against FastANI's 1,638.9 s (about 11x faster), but its search phase took 70.2 s against FastANI's 28.8 s; both tools ran out of 64 GB and were run in batches whose times were summed, which may inflate their search times.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> skani outperforms FastANI in accuracy and speed (>20× faster) for fragmented, incomplete MAGs.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> yet it is >500 times faster than ANIm and >50 times faster than FastANI for computing the distance matrix
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> skani is much faster than FastANI for querying (>20 times on the E. coli dataset) and is >2.5 times faster than Mash for indexing.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> skani can do all-to-all comparisons on a set of 4,233 bacterial genomes as quickly as Mash due to the fast filtering of unrelated genomes.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> but FastANI does more comparisons due to a slightly larger valid ANI range.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> FastANI indexing and query times were estimated from the output.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> FastANI times are not shown for the GTDB and refseq-rc datasets for fairness to FastANI
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> All runtimes were benchmarked on a Intel Xeon CPU at 3.10 GHz machine with 64 cores and 240 GB RAM as a Google Cloud instance with a persistent SSD disk.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> Unless otherwise specified, all programs were run using 50 threads.
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> a drawback of skani is that the index file sizes are larger than pure sketching methods
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> Scripts and notebooks for reproducing all figures is available at
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> skani v0.1.4’s source code is deposited at
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> Published : 21 September 2023
>
> — [nature.com/articles/s41592-023-02018-3](https://www.nature.com/articles/s41592-023-02018-3)

> skani is about 40-50x faster than FastANI. On very diverse datasets, skani is almost as fast as Mash.
>
> — [github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13…](https://github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13ef3114638/README.md)

> skani is now ~2x faster and uses ~30% less memory, with results unchanged.
>
> — [github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13…](https://github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13ef3114638/README.md)

> Pure sketching methods (e.g. Mash) may underestimate ANI for incomplete MAGs.
>
> — [github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13…](https://github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13ef3114638/README.md)

> Engineering changes: skani takes ~30-40% less memory than before but is ~5-10% slower.
>
> — [github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13…](https://github.com/bluenote-1577/skani/blob/b1c7b005f3731a7a913e62ea05dca13ef3114638/CHANGELOG.md)

> The evaluation is conducted on a machine with a 16-core Intel i7-11700K CPU with up to 5.0 GHz frequency, 2TB NVMe PCIe 4.0 storage, and 64GB of DDR4 memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML)

> We divided FastANI and Skani executions into smaller batches and measured the accumulative runtime.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML)

> Table 4. Benchmarking peak memory consumption and runtime for single-query search on GTDB MAGs dataset.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML)

> FastANI OOM 1,638.9 s OOM 28.8 s
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML)

> Skani 5.3GB 149.6 s OOM 70.2 s
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11281827/fullTextXML)

</details>
