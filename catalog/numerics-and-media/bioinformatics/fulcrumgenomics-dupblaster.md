# dupblaster (streaming duplicate marking)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> samblaster-style streaming duplicate marker in Rust; about 14x faster than Picard MarkDuplicates and samtools markdup and 2x faster than samblaster on 8x WGS.

| | |
|---|---|
| **Beats** | Picard 3.4.0 MarkDuplicates and samtools markdup 1.23; samblaster 0.1.26 (C++) as the streaming equivalent |
| **Claimed result** | 8x WGS, x86 r8i.4xlarge: dupblaster 60.0 s vs Picard 3.4.0 825.2 s (13.8x), samtools markdup 808.2 s (13.5x), samblaster 123.4 s (2.1x); RSS 1248 MB vs 8578 MB for Picard. Graviton4 r8g.4xlarge: 40.2 s vs 1006.1 s for Picard (25.0x) and 865.2 s for samtools markdup (21.5x). |
| **Workload** | Duplicate marking of an 8x WGS query-grouped BAM (67 GB) from NYGC 1000 Genomes HG03953, input pre-warmed in page cache and output written to a FIFO drained to /dev/null; format conversion and required sorts outside the timed window. |
| **Metric** | time |
| **Hardware** | AWS r8i.4xlarge (Intel, 16 vCPU, 123 GiB) and r8g.4xlarge (Graviton4, 16 vCPU, 123 GiB) |
| **OS** | Amazon Linux 2023 (the pipeline's tested OS; the run's OS is not stated) |
| **Toolchain** | cargo build --release --workspace on the stable channel (rust-toolchain.toml); rustc version not stated |
| **Measured** | 2026-06-13 |
| **Last commit** | 2026-11-07 |
| **Platforms** | Linux x86_64 and aarch64, macOS arm64 |
| **Install** | conda install -c bioconda dupblaster |
| **Links** | [repository](https://github.com/fulcrumgenomics/dupblaster) · [benchmark](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md) |

## Verdict

On an 8x WGS BAM on a 16-vCPU Intel instance, dupblaster marked duplicates in 60.0 s against 825.2 s for Picard, 808.2 s for samtools markdup and 123.4 s for samblaster, with 100% paired-read concordance with Picard. The test feeds input from page cache and writes to a FIFO, which matches its intended aligner-to-sorter pipe use, and samtools markdup's required fixmate and sort steps are left out of its time.

**Why tier A:** Public Snakemake pipeline with raw result TSVs committed, AWS instance types and core counts stated, tool versions listed, and a separate equivalence checker against Picard. First-party, a single replicate, and the rustc version is only pinned to stable.

## Use it when

- You pipe aligner output straight into a sorter and want duplicates marked in between
- You want Picard-concordant paired-read duplicate calls and Picard-style metrics without the JVM's 8.5 GB of memory

## Skip it when

- Your BAMs are already coordinate-sorted: it needs query-grouped input
- You need exact Picard handling of orphan and single-end reads without the slower picard-exact mode (default strand-aware mode is 75.5% concordant on those)

## How it is fast

It marks duplicates in one streaming pass over query-grouped aligner output, so no coordinate sort is needed first (the samblaster approach). Per-record work is kept small with SIMD SAM parsing, few allocations and a partitioned hash table for the coordinate index, and reading and writing run on their own threads with lock-free ring buffers.

## What it costs

- Writes about 16 bytes of temporary disk per read pair on every run for the sequencing-vs-library duplicate split (about 5 GB for a 30x human genome)
- SAM text input costs 1.5-2.4x the wall time of BAM input

## Problems with the evidence

- Single replicate per tool; dupblaster 0.1.0 was benchmarked
- Input was served from page cache and output to a FIFO, so storage speed is excluded by design
- samtools markdup's timed window excludes the fixmate -m and coordinate sort it needs, which favors samtools

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked on two AWS instance classes — `r8i.4xlarge` (Intel x86) and `r8g.4xlarge` (Graviton4), each 16 vCPU / 123 GiB RAM.
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> The input is 8× WGS downsampled from NYGC 1000 Genomes sample HG03953 (bwa-mem aligned, retaining supplementary alignments): a 67 GB query-grouped BAM, or 83 GB as SAM text.
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> Each tool's input is pre-warmed into the page cache so the timed read runs at RAM speed, and each tool writes its output to a FIFO drained to `/dev/null`
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> The numbers below are dupblaster 0.1.0, a single replicate, taken 2026-06-13
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | dupblaster 0.1.0 (BAM) | 60.0 | 68.6 | 1248 | 1.0× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | samblaster 0.1.26 | 123.4 | 123.4 | 1425 | 2.1× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | Picard 3.4.0 | 825.2 | 1250.1 | 8578 | 13.8× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | samtools markdup 1.23 | 808.2 | 795.2 | 218 | 13.5× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | dupblaster 0.1.0 (BAM) | 40.2 | 60.0 | 1236 | 1.0× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | Picard 3.4.0 | 1006.1 | 1504.1 | 8523 | 25.0× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | samtools markdup 1.23 | 865.2 | 864.0 | 217 | 21.5× |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> `samtools markdup`'s timed window excludes the `fixmate -m` + coordinate-sort prep it requires; the other tools consume the query-grouped input directly.
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> | dupblaster 0.1.0 (strand-aware) | 100% | 75.5% | yes |
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> SIMD SAM parsing, minimal allocations, and a hand-tuned partitioned hash table for the coordinate index
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> 16 bytes per pair, so ~5 GB for a 30x human genome
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> (~1.5–2.4× the wall time, identical marking)
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/README.md)

> Amazon Linux 2023 (x86_64 and aarch64) and macOS arm64.
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/benchmark-pipeline/README.md)

> ( cd "$REPO_ROOT" && cargo build --release --workspace )
>
> — [github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45…](https://github.com/fulcrumgenomics/dupblaster/blob/d13dc3935fe09626ee08ce45075a331c95291a77/benchmark-pipeline/install.sh)

</details>
