# pmdshodh (ancient DNA damage scoring and filtering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of PMDtools' ancient-DNA damage scoring; filtering 32-39x faster than the PMDtools pipeline on one thread and over 200x on 8 threads.

| | |
|---|---|
| **Beats** | PMDtools 0.60 (Python) in the nf-core/eager pipeline (samtools view \| pmdtools.py \| samtools view); metaDMG-cpp pmd for per-read scores |
| **Claimed result** | Filter at PMD >= 3, 1 thread: BER11_L_NOuser (14.0 M reads) 49.5 s vs 1,579.1 s for the PMDtools pipeline (31.9×); Motala3 (23.6 M reads) 54.8 s vs 2,129.0 s (38.9×); 8 threads 7.6 s (208×) and 9.8 s (217×). --pmdtools-compat, 1 thread: 57.9 s (27.3×) and 62.8 s (33.9×). Per-read scores vs metaDMG pmd, 1 thread: 48.8 s vs 61.7 s and 60.6 s vs 71.9 s. |
| **Workload** | Scoring every read of a BAM for post-mortem deamination damage and keeping reads with PMD score at least 3, on an ancient horse library (ERR1892229 subset) and a Mesolithic human BAM (ERR577494); medians of 5 runs. |
| **Metric** | time |
| **Hardware** | Intel Core i5-13500H laptop: 12 cores (4P + 8E), 16 threads; WSL sees 7.6 GB RAM |
| **OS** | WSL 2 (Ubuntu 24.04) on Windows 11 |
| **Toolchain** | Rust 1.99.1, cargo build --release with the default release profile |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS and Windows; SAM, BAM and CRAM input |
| **Install** | conda install -c bioconda pmdshodh, pip install pmdshodh, or cargo install pmdshodh |
| **Links** | [repository](https://github.com/dpatel511/pmdshodh) · [documentation](https://docs.rs/pmdshodh) · [benchmark](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md) |

## Verdict

Filtering at PMD score 3, it took 49.5 s and 54.8 s on one thread against 1,579.1 s and 2,129.0 s for the PMDtools pipeline on two real ancient-DNA BAMs (31.9x and 38.9x), and 27-34x in its PMDtools-compatible mode. Against the C++ metaDMG it is only 13-32% faster on one thread. PMDtools was timed in an earlier session on the same laptop, and background load moved run times by about 20%.

**Why tier A:** Scripts, exact commands, input checksums, the CPU, OS, Rust 1.99.1 with the default release profile and the median-of-5 protocol are all stated, with run-to-run ranges. First-party, on a laptop under WSL 2 with other applications running, and the baseline was timed four days earlier.

## Use it when

- You filter ancient-DNA BAMs by PMD score (for example in nf-core/eager) and PMDtools dominates the step
- You want PMDtools' scoring model with its known errors fixed, or reproduced with --pmdtools-compat

## Skip it when

- You only need per-read scores and already use metaDMG: the single-thread gap is 13-32%
- You feed it CRAM written against a masked reference: the checksum check fails

## How it is fast

It reads and writes BAM/CRAM directly in one compiled, multithreaded process, instead of decoding to SAM text with samtools, scoring line by line in a Python script, and re-encoding with a second samtools process.

## What it costs

- CRAM input is about 3-4x slower than BAM and uses about 1.2 GB because whole reference sequences are loaded
- Default mode fixes PMDtools errors, so scores differ from PMDtools unless --pmdtools-compat is used

## Problems with the evidence

- PMDtools was timed on 2026-11-13 and pmdshodh on 2026-11-17, not in the same session
- Laptop under WSL 2 with other applications running; background load moved times by about 20% in one block
- Two double-stranded libraries only; alpha status

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> | PMDtools pipeline (2026-11-13) | 1,579.1 s (26.3 min) | 2,129.0 s (35.5 min) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | pmdshodh `filter`, 1 thread | 49.5 s (**31.9×**) | 54.8 s (**38.9×**) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | pmdshodh `filter`, 8 threads | 7.6 s (208×) | 9.8 s (217×) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | pmdshodh `filter --pmdtools-compat`, 1 thread | 57.9 s (27.3×) | 62.8 s (33.9×) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | | BER11_L_NOuser (14.0 M reads) | Motala3 (23.6 M reads) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | metaDMG `pmd`, `-@ 1` | 61.7 s | 71.9 s |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | pmdshodh `score`, 1 thread | **48.8 s** | **60.6 s** |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> metaDMG took 13–32% longer per pair on BER11_L_NOuser and 6–20% longer on Motala3.
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> Speed-ups are relative to the PMDtools pipeline on the same input, measured on 2026-11-13. The two tools were not timed in the same session.
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | CPU | Intel Core i5-13500H laptop: 12 cores (4 performance + 8 efficiency), 16 threads |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | OS | WSL 2 (Linux 6.18.58.1-microsoft-standard-WSL2), Ubuntu 24.04, on Windows 11; WSL sees 7.6 GB RAM |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> | pmdshodh | commit `144080e` (0.2.1 source), `cargo build --release` (Rust 1.99.1, default release profile) |
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> Each configuration ran **5 times**. All times are medians of 5 runs unless a row says otherwise.
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> In the BER11_L_NOuser block the machine sped up and slowed down by about 20% between runs
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> samtools view -h in.bam | python3 -W ignore pmdtools.0.60.py --threshold 3 --header | samtools view -b -o out.bam -
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> Timings ran one after another, never in parallel, from 12:15 to 14:30 UTC on 2026-11-17
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/docs/benchmarks.md)

> It uses the scoring model of [PMDtools](https://github.com/pontussk/PMDtools) 0.60 and fixes PMDtools' known errors by default; `--pmdtools-compat` reproduces PMDtools for comparisons.
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/README.md)

> With `filter -r -@ 8`, CRAM took 38.7 s (horse) and 58.5 s (human) with peak memory of 1,190 MB and 1,248 MB, against 12.6 s and 14.8 s with 112 MB for the same reads as BAM
>
> — [github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb6…](https://github.com/dpatel511/pmdshodh/blob/90e212aef2fe1fb33ab24bea7559bfb63bbd98c4/README.md)

</details>
