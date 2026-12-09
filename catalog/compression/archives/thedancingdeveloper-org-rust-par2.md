# rust-par2 (PAR2 verify and repair)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust PAR2 verify and repair library; verifies damaged sets 1.5x faster than par2cmdline-turbo, but a full repair is slower unless verify was already run.

| | |
|---|---|
| **Beats** | par2cmdline-turbo (version not stated) |
| **Claimed result** | 1 GB random data, 3% damage, 8% redundancy, 768 KB blocks: verify intact 1.4s vs 1.3s (~1.0x), verify damaged 2.8s vs 4.1s (1.5x faster), repair 3.4s vs 3.7s (1.1x faster) using repair_from_verify; standalone repair() ~6.5s. |
| **Workload** | Verifying and repairing a 1 GB random-data PAR2 set with 3% damage and 8% recovery data at 768 KB block size |
| **Metric** | wall time (s) |
| **Hardware** | 16-thread AMD/Intel system (model not stated) |
| **Last commit** | 2026-10-23 |
| **Platforms** | Any Rust target; AVX2/SSSE3 GF(2^16) kernels on x86_64 with a scalar fallback; MSRV 1.85 |
| **Install** | cargo add rust-par2 |
| **Links** | [repository](https://github.com/TheDancingDeveloper-org/Rust-PAR2) · [documentation](https://docs.rs/rust-par2) · [benchmark](https://github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb244779ac9fdaaeac7fd357923cab/README.md) |

## Verdict

Verifying a damaged set is 1.5x faster (2.8 vs 4.1 s), but the 1.1x repair win times repair_from_verify alone, after a verify pass has already run; the standalone repair() that does both takes about 6.5 s against par2cmdline-turbo's 3.7 s. Intact verification is level.

**Why tier C:** First-party table with one workload and a vague machine ('16-thread AMD/Intel system'), no version of par2cmdline-turbo, no toolchain and no published harness output.

## Use it when

- You embed PAR2 verification in a Rust program (a downloader, a backup tool) instead of shelling out
- Your workflow verifies first and repairs only when needed, so repair_from_verify applies

## Skip it when

- You need to create PAR2 files; it only verifies and repairs
- One-shot repair speed matters: par2cmdline-turbo was faster end to end

## How it is fast

GF(2^16) multiply-accumulate runs in AVX2 or SSSE3 split-table kernels (about 15 GB/s per the README), slice checksums are computed incrementally, and repair inverts the Vandermonde submatrix once before reconstructing blocks.

## What it costs

- No PAR2 creation

## Problems with the evidence

- The repair comparison excludes rust-par2's verify pass; par2cmdline-turbo's figure presumably includes its own
- One synthetic workload on an unnamed machine
- par2cmdline-turbo version and flags not stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> Parses PAR2 parity files, verifies data file integrity, and repairs damaged or missing files using Reed-Solomon error correction -- all without any C dependencies. Competitive with par2cmdline-turbo on repair performance, and faster on verification.
>
> — [github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb24477…](https://github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb244779ac9fdaaeac7fd357923cab/README.md)

> Benchmarked against [par2cmdline-turbo](https://github.com/animetosho/par2cmdline-turbo) on 1 GB random data with 3% damage, 8% redundancy, 768 KB block size (16-thread AMD/Intel system):  | Operation         | rust-par2 | par2cmdline-turbo | Ratio            | |-------------------|-----------|-------------------|------------------| | Verify (intact)   | 1.4s      | 1.3s              | ~1.0x      …
>
> — [github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb24477…](https://github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb244779ac9fdaaeac7fd357923cab/README.md)

> | Path     | Width   | Throughput (single core)  | |----------|---------|--------------------------| | AVX2     | 256-bit | ~15 GB/s                 | | SSSE3    | 128-bit | ~8 GB/s                  | | Scalar   | 16-bit  | ~0.3 GB/s                |
>
> — [github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb24477…](https://github.com/TheDancingDeveloper-org/Rust-PAR2/blob/d6e96b51e7bb244779ac9fdaaeac7fd357923cab/README.md)

</details>
