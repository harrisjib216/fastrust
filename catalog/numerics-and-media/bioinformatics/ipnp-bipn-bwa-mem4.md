# bwa-mem4 (byte-identical Rust port of bwa-mem2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (htslib vendored for BAM/CRAM output)` · `MIT` · 🟢 active

> Rust reimplementation of bwa-mem2 with byte-identical index and SAM output; 8x faster on a 30x genome on Apple M4 and 5-6x on x86 runners in the authors' tests.

| | |
|---|---|
| **Beats** | bwa-mem2 2.3 (C++), the standard short-read aligner; also the fg-labs/bwa-mem3 fork |
| **Claimed result** | GIAB HG002 32.9x WGS, Apple M4 Max, -t12: single-end 594.1 s vs 4776.6 s (8.04x), paired-end 1941.7 s vs 17114.8 s (8.81x), index build 140.1 s vs 499.4 s (3.57x); peak RSS 9.5 GB vs 23.2 GB. x86 GitHub runners, chr21, 2M pairs: 42.5 s vs 230.7 s on EPYC 7763 real reads (5.4x), 35.5 s vs 217.5 s on EPYC 9V74 (6.1x). Against fg-labs/bwa-mem3: 1.06x-1.15x on real reads on x86. |
| **Workload** | Short-read alignment of GIAB HG002 2x150 reads against GRCh38 (full 30x run and 2M-pair subsets), plus chr21 real and simulated 2M-pair runs on x86 and Arm runners; every run's SAM records md5-checked against bwa-mem2. |
| **Metric** | time |
| **Hardware** | Apple M4 Max (12P + 4E, 128 GiB) for the full-genome run; 4-vCPU GitHub runners (AMD EPYC 7763, 9V74, 9V45, Arm Neoverse N2) for the x86/Arm head-to-head |
| **OS** | macOS (M4 Max run); Linux GitHub runners |
| **Toolchain** | Plain cargo build --release (not PGO); Rust 1.96 pinned in CI; x86 builds for x86-64-v3 |
| **Measured** | 2026-11-15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS and Linux, x86_64 (AVX2/AVX-512 runtime dispatch) and aarch64 |
| **Install** | bioconda bwa-mem4, or cargo build --release |
| **Links** | [repository](https://github.com/IPNP-BIPN/bwa-mem4) · [benchmark](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md) |

## Verdict

With md5-checked byte-identical SAM output, bwa-mem4 aligned a full 30x human WGS 8.04x (single-end) and 8.81x (paired-end) faster than bwa-mem2 2.3 on an Apple M4 Max. On x86 cloud runners (chr21, 2M pairs) it was 5.4-6.6x faster than bioconda's bwa-mem2. The README says the arm64 ratio does not transfer unchanged to x86, and the x86 gap was 1.4-1.9x only a few weeks earlier, so the numbers are moving fast.

**Why tier A:** Benchmark script and raw logs are committed, the build (plain cargo build --release, Rust 1.96 pinned in CI), thread counts, host CPU and load conditions are stated, and output identity is checked on every run. First-party; the full-genome run ran once per tool on a desktop, and the x86 numbers come from shared 4-vCPU GitHub runners.

## Use it when

- You run bwa-mem2 and need identical output (validated pipelines) in less time and about 40% of the memory
- You align on Apple Silicon or Arm servers, where the measured gap is largest

## Skip it when

- You already use fg-labs/bwa-mem3: the gap there is 1.06-1.15x on real reads on x86
- You need a long-standing, widely audited aligner: the project and its numbers change week to week

## How it is fast

Same algorithm and same output bytes as bwa-mem2, with the work cut down: mate rescue uses an exact k-mer window filter and banded kernels sized to the best ungapped run, extension jobs are deduplicated and tightly banded, the global CIGAR DP is skipped when the diagonal must win, and reads stay 2-bit packed. The Smith-Waterman kernels are vectorized for NEON, AVX2 and AVX-512.

## What it costs

- bwa's long-read presets are routed to a different mapper (rammap) rather than reproduced byte for byte
- A plain x86-64 baseline build is about 12% slower than the x86-64-v3 build

## Problems with the evidence

- The 8x headline is arm64; the README says it should not be assumed portable to x86_64, where only chr21 runs on shared 4-vCPU runners exist
- On 6 Nov 2026 the x86 ratio against bwa-mem2 was 1.38x-1.92x on chr21 and fg-labs/bwa-mem3 was ahead; the lead appeared within about ten days
- The full 30x sample ran once per tool on a desktop at a load average of 5-6
- The bwa-mem2 binary on the M4 run is Homebrew's, which prints version 2.2.1

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> whose acceptance criterion is **byte-identical output**: the same index files and the same SAM bytes as the reference C binary.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | index build, GRCh38 | 499.4 s | 140.1 s | 3.57x | 78.7 / 73.8 GB | 5 files identical |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | full 30x SE, 353,517,767 records | 4776.6 s | 594.1 s | **8.04x** | 23.2 / 9.5 GB | identical |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | full 30x PE, 707,312,349 records | 17114.8 s | 1941.7 s | **8.81x** | 22.8 / 9.8 GB | identical |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> Measured on a real 32.9x human WGS (GIAB HG002, 2x150), not simulated reads and not a sampled subset, on 15 Nov 2026
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> - Apple M4 Max (12P + 4E, 128 GiB), `-t12 -K 100000000`, bwa-mem2 2.3 from Homebrew (its `version` prints 2.2.1). bwa-mem4 is a plain `cargo build --release` of 4.5.0 (sha256 `51c5320c...`), not PGO.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> - The full sample ran once per tool. The 2M-pair subset ran 5 times, interleaved.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> These speed ratios are arm64/NEON measurements and do not transfer unchanged to x86_64.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | AMD EPYC 7763 (Zen 3, AVX2) | real (GIAB) | **42.5 s** | 48.9 s | 230.7 s | 1.15x | 5.4x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | | simulated | **48.8 s** | 73.2 s | 322.4 s | 1.50x | 6.6x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | AMD EPYC 9V74 (Zen 4, AVX-512) | real (GIAB) | **35.5 s** | 40.9 s | 217.5 s | 1.15x | 6.1x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | AMD EPYC 9V45 (Zen 5, AVX-512) | real (GIAB) | **25.8 s** | 27.3 s | 164.8 s | 1.06x | 6.4x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> On other CPUs (`head-to-head` workflow, 15 Nov 2026, 4-vCPU GitHub runners, chr21, 2M pairs, 4.5.0's code, bwa-mem3 0.17.0 and bwa-mem2 2.3 from bioconda, the same records from all three; bwa-mem4 built for `x86-64-v3` on x86 and plain `--release` on arm64
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | AMD EPYC 7763 (Zen 3, AVX2 only), 6 Nov 2026 | 165.67 s | 86.30 s | - | 1.92x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> | Intel Xeon Platinum 8573C (Emerald Rapids), Aug 2026 | 128.80 s | 93.17 s | 88.28 s | 1.38x |
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> This section said the opposite on 6 Nov: the fork was then 1.8-2.25x ahead on x86.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> The gap was closed by mate rescue (an exact k-mer window filter, banded kernels sized to the best ungapped run, the suboptimal score computed only where SAM output reads it), extension (deduplicated and tightly banded jobs, a proof that skips the global CIGAR DP when the diagonal must win) and memory (80-byte alignment regions, reads kept 2-bit packed).
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> A build for the plain x86-64 baseline (no `target-cpu`) is about 12% slower than `x86-64-v3`
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> Each run waited for a 1-min load average under 6 before starting (5.1-6.0 at the starts)
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

> Rust 1.96. macOS and Linux, on both x86_64 and aarch64.
>
> — [github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe9…](https://github.com/IPNP-BIPN/bwa-mem4/blob/897c13c1b820044534a48479884f7fe97a5ae541/README.md)

</details>
