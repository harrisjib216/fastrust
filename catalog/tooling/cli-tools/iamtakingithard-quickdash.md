# QuickDash (file hash and SFV verifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Command-line file hasher and SFV verifier that checked a small tree in 10.7 ms against QuickSFV's 83.7 ms.

| | |
|---|---|
| **Beats** | QuickSFV (Windows SFV checker) |
| **Claimed result** | CRC32 verification of an SFV file: QuickDash 10.7 ms vs QuickSFV 83.7 ms (about 7.8x, derived from page data). |
| **Workload** | Verifying the CRC32 checksums in TEST.sfv covering QuickDash's own source files |
| **Metric** | wall-clock time (hyperfine mean) |
| **Hardware** | AMD Ryzen 5 1600 |
| **OS** | Windows 10 |
| **Measured** | 2021-06 |
| **Last commit** | 2025-03-09 |
| **Platforms** | Windows, macOS and Linux (prebuilt binaries) |
| **Install** | cargo install quickdash |
| **Links** | [repository](https://github.com/iamtakingithard/QuickDash) · [benchmark](https://github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc5b64c45ae528aa1/README.md) |

## Verdict

The single hyperfine comparison has QuickDash verifying CRC32s in 10.7 ms against QuickSFV's 83.7 ms, about 7.8x, but the input is QuickDash's own source tree, so both runs are a few tens of milliseconds and mostly process start-up (QuickSFV is a GUI program). Nothing larger, and no other hashing tool, was measured, and the numbers are from June 2021.

**Why tier C:** First-party hyperfine output with the commands and the CPU and OS stated; tool versions and input size not stated, no benchmark script.

## Use it when

- Scripted creation or verification of checksum lists, including SFV files, across many files

## Skip it when

- You only need one algorithm on Linux, where coreutils' sha256sum or cksum already ship
- Large single files, where the benchmark says nothing about throughput

## How it is fast

Hashes files in parallel with rayon using native hash crates (crc32fast, blake3, sha2 and others), as a console program with no GUI start-up.

## What it costs

- Different command-line syntax from QuickSFV and coreutils

## Problems with the evidence

- Input is a small source tree, so the comparison is dominated by start-up
- QuickSFV is a GUI application; its version is not stated
- One machine, June 2021

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were performed under Windows 10 with Ryzen 5 1600.
>
> — [github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc…](https://github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc5b64c45ae528aa1/README.md)

> It was checking the hashed the source code of the QuickDash.
>
> — [github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc…](https://github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc5b64c45ae528aa1/README.md)

> Benchmark #1: quickdash.exe -a CRC32 --verify -f TEST.sfv Time (mean ± σ):      10.7 ms ±   2.9 ms    [User: 12.8 ms, System: 3.2 ms]
>
> — [github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc…](https://github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc5b64c45ae528aa1/README.md)

> Benchmark #2: quicksfv.exe TEST.sfv Time (mean ± σ):      83.7 ms ±  16.0 ms    [User: 30.9 ms, System: 28.0 ms]
>
> — [github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc…](https://github.com/iamtakingithard/QuickDash/blob/9c80d4da23328aa2d158bdfcc5b64c45ae528aa1/README.md)

</details>
