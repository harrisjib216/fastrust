# isONform Rust port (isoform reconstruction from long cDNA reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust port of the Python isONform isoform caller; 4.7-11.2x faster on ONT corpora and 50x on PacBio HiFi in the same-machine harness, at comparable accuracy but not identical output.

| | |
|---|---|
| **Beats** | The original Python isONform (3.10, with networkx, parasail and spoa), the reference implementation the port replaces |
| **Claimed result** | Default port vs Python: 31.7s vs 354.8s (11.2x), 47.1s vs 241.0s (5.1x), 199.5s vs 1 817.3s (9.1x), 10.9s vs 51.5s (4.7x), 1 312.6s vs 11 440.4s (8.7x) on ONT corpora; 141.4s vs 7 108.0s (50.3x) on PacBio HiFi SIRV. Faithful (byte-identical) mode: 1.3x to 3.5x |
| **Workload** | Isoform reconstruction on seven corpora of clustered (and for ONT, isONcorrect-corrected) long cDNA reads, 10,000 to 1,000,000 reads, SIRV spike-ins and Drosophila, with --t 8 --split_wrt_batches --iso_abundance 5 |
| **Metric** | wall-clock time (single run) and peak RSS |
| **Hardware** | Apple M4 Max, 16 cores (12 performance + 4 efficiency), 64 GB RAM |
| **OS** | macOS 26.5.1 |
| **Toolchain** | cargo build --release (rustc version not stated); Python 3.10.21 for the reference |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-09 |
| **Platforms** | Linux and macOS; needs cmake and libclang for the default WFA2 aligner |
| **Install** | git clone https://github.com/aljpetri/isONform.git && cd isONform/rust && cargo build --release |
| **Links** | [repository](https://github.com/aljpetri/isONform) · [documentation](https://github.com/aljpetri/isONform#readme) · [benchmark](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/Port-benchmark.md) |

## Verdict

With 8 threads on the same machine, the default Rust port ran 4.7x to 11.2x faster than the Python reference on five ONT corpora (for example 1,312.6 s vs 11,440.4 s on 1M Drosophila reads) and 50.3x faster on PacBio HiFi SIRV (141.4 s vs 7,108.0 s), with lower peak memory on most corpora. The default mode does not reproduce Python's output exactly; the byte-identical --faithful mode measured only 1.3x to 3.5x faster (in its older pure-Rust parasail form).

**Why tier C:** First-party, but the machine, OS, thread count, flags, Python dependency versions and harness are all stated and public; single runs per configuration and no rustc version.

## Use it when

- You run the isON pipeline (isONclust, isONcorrect, isONform) on large ONT or PacBio cDNA datasets
- Python isONform takes hours or days, as on PacBio HiFi

## Skip it when

- You need byte-identical output to published Python isONform results and cannot accept the slower --faithful mode

## How it is fast

Compiled graph construction and traversal in place of networkx, multithreaded batches, and the WFA2 wavefront aligner in place of parasail for the pairwise alignments that dominate run time on long, accurate reads.

## What it costs

- Default build needs cmake and libclang for WFA2; without them it is slower
- Not published on crates.io; build from the repository

## Problems with the evidence

- Every number is a single run
- Default mode does not produce identical output to Python; accuracy is reported as comparable
- The faithful column was measured with the pure-Rust parasail; linking parasail's C library is reported to make it 1.4-2.3x faster, re-measured on only three corpora
- No Python run on the largest PacBio corpus; its 21.4x is default vs faithful

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | `sirv_sim_gene` | 354.8s · 1 426 MB | 100.1s (**3.5x**) · 1 292 MB | **31.7s (11.2x)** · 1 342 MB | | `sirv_real` | 241.0s · 1 074 MB | 186.6s (1.3x) · 1 032 MB | **47.1s (5.1x)** · 642 MB | | `sirv_real_deep` | 1 817.3s · 1 896 MB | 1 421.8s (1.3x) · 2 081 MB | **199.5s (9.1x)** · 1 598 MB | | `droso` | 51.5s · 385 MB | 26.0s (2.0x) · 259 MB | **10.9s (4.7x)** · 482 MB | | `droso_deep` | 11 440…
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/Port-benchmark.md)

> | machine | Apple M4 Max, 16 cores (12 performance + 4 efficiency), 64 GB RAM | | OS | macOS 26.5.1 | | threads | `--t 8` for every run, python and Rust alike |
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/Port-benchmark.md)

> Every number here is a single measured run, not an estimate.
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/Port-benchmark.md)

> By default the Rust port is **5–11×** faster than the python implementation on ONT data and **~50×** on PacBio HiFi, at comparable accuracy, though it does not produce identical output.
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/README.md)

> `--faithful` reproduces the python implementation byte for byte, at about **2–3×** its speed.
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/README.md)

> Linking parasail's C library makes that configuration 1.4--2.3x faster again without changing its output
>
> — [github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969…](https://github.com/aljpetri/isONform/blob/ea7e98325830c1eacd065f204182b1969854e873/Port-benchmark.md)

</details>
