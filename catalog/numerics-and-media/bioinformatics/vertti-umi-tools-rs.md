# umi-tools-rs (UMI-tools drop-in)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust drop-in for UMI-tools with the same flags and output; claims 16-90x speedups, but only as ratios on small test inputs with startup included.

| | |
|---|---|
| **Beats** | UMI-tools 1.1.6 (Python) extract, whitelist, dedup, group and count |
| **Claimed result** | hyperfine vs UMI-tools 1.1.6, end-to-end including process startup: extract 16.1–37.7x, whitelist 30.5x, dedup 37.5x, group 15.7x, count 90.3x, count_tab 68.5x. |
| **Workload** | extract on a 100k-read subset and the full R1 FASTQ of 10x Genomics hgmm_100; dedup, group and count on UMI-tools' chr19 test BAMs. |
| **Metric** | time |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux x86_64 and aarch64, macOS Apple Silicon and Intel |
| **Install** | cargo install umi-tools-rs, or bioconda umi-tools-rs |
| **Links** | [repository](https://github.com/vertti/umi-tools-rs) · [documentation](https://docs.rs/umi-tools-rs) · [benchmark](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md) |

## Verdict

The README reports 15.7x-90.3x speedups over UMI-tools as ratios only, with no absolute times, machine or raw results. The dedup, group and count numbers come from UMI-tools' small chr19 test BAMs and include process startup, which favors a native binary on short runs, and the README itself says the count benchmarks are noisy. Only extract was timed on a real 10x Genomics FASTQ. A large speedup over Python UMI-tools is plausible, but the published figures do not support the specific multiples on production-sized data.

**Why tier C:** First-party hyperfine runs (2 warmups, at least 5 runs) with a public script and data setup, but no hardware, no absolute timings and no committed results.

## Use it when

- UMI-tools extract or dedup is a bottleneck and you want the same flags and output
- You can confirm the speedup on your own data first

## Skip it when

- You need published, production-scale timings before switching

## How it is fast

A compiled reimplementation of UMI-tools' commands replaces the Python interpreter and per-read Python objects; the README gives no further mechanism.

## What it costs

- A young reimplementation; output parity is claimed but not quantified in the README

## Problems with the evidence

- Ratios only: no absolute times, hardware or committed results
- dedup, group and count were timed on UMI-tools' small chr19 test BAMs, where process startup weighs heavily
- First-party

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Measured after v2.0.0 ([commit 7c36cb7](https://github.com/vertti/umi-tools-rs/commit/7c36cb7)) with [hyperfine](https://github.com/sharkdp/hyperfine) against UMI-tools 1.1.6 on the bundled benchmark inputs:
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `extract` | **16.1–37.7x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `whitelist` | **30.5x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `dedup` | **37.5x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `group` | **15.7x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `count` | **90.3x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> | `count_tab` | **68.5x** |
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> These are end-to-end command timings, including process startup. Speedups depend on input size and workload; the short count benchmarks have higher timing variability.
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/README.md)

> CHR19_BAM="$UMI_TOOLS_TESTS_DIR/chr19.bam"
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/benchmarks/run.sh)

> run_benchmark "full" "$DATA_DIR/hgmm_100_R1.fastq.gz"
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/benchmarks/run.sh)

> --min-runs 5
>
> — [github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fc…](https://github.com/vertti/umi-tools-rs/blob/7f66c9276a8f42a9cf4c7363dfdd0fccd767089c/benchmarks/run.sh)

</details>
