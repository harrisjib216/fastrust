# pxs (Parallel X-Sync, fixed-block sync for large mutable files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Integrity-first sync tool for large files changed in place (PGDATA, VM images); 2-3x faster than rsync in its author's rough local timings.

| | |
|---|---|
| **Beats** | rsync (version not stated), local copies |
| **Claimed result** | 0.3.2 (2026-03-18), ./benchmark.sh: 1 GiB full copy pxs about 0.21s vs rsync 0.64s; 1 GiB with one 64 KiB change 0.53s vs 1.05s; no-change pass 0.003s vs 0.046s. 0.4.0, local_pxs_vs_rsync.sh with --checksum: 100 MiB aligned overwrite 0.043s vs 0.136s; 100 MiB prepend-byte shift 0.051s vs 0.985s |
| **Workload** | Local sync of a 1 GiB random file (full copy, one 64 KiB in-place change, no change) and of a 100 MiB file with an aligned 64 KiB overwrite or a one-byte prepend, checksums forced |
| **Metric** | Wall time (shell time, single runs) |
| **Toolchain** | cargo build --release |
| **Measured** | 2026-03-18 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Linux and macOS (local, SSH and raw TCP transports) |
| **Install** | cargo install pxs |
| **Links** | [repository](https://github.com/nbari/pxs) · [documentation](https://docs.rs/pxs) · [benchmark](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/CHANGELOG.md) |

## Verdict

The project claims only to beat rsync in the workloads it targets, and its changelog's local runs bear that out: a 1 GiB full copy took about 0.21 s against rsync's 0.64 s, a 64 KiB change to that file 0.53 s against 1.05 s, a no-change pass 0.003 s against 0.046 s, and with --checksum on both a 100 MiB aligned overwrite 0.043 s against 0.136 s. These are rough single timings on an unstated machine, and the delta cases force rsync's delta algorithm (--no-whole-file), which rsync turns off by default for local copies.

**Why tier C:** First-party; the scripts are in the repository, but the results are 'about' figures from single time runs recorded in the changelog with no machine, filesystem or rsync version.

## Use it when

- Repeated refreshes of large files modified in place, such as PostgreSQL data directories or VM images

## Skip it when

- Files where data shifts (insertions), which fixed blocks cannot match
- You need rsync's full option set (-aHAXx parity)

## How it is fast

It compares fixed 128 KiB blocks hashed in parallel (BLAKE3) instead of rsync's rolling checksum, walks trees concurrently, compares mmap-backed slices locally, tries a filesystem clone or reflink before copying staged data, and can skip SSH with raw TCP and zstd-compressed block batches.

## What it costs

- Not a drop-in rsync replacement; different CLI subcommands (sync, push, pull, serve)

## Problems with the evidence

- Single 'about' timings with no machine, filesystem or rsync version
- The delta benchmarks force rsync's --no-whole-file, which local rsync copies do not use by default
- The README itself says pxs is not universally faster than rsync

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It keeps existing copies accurate across local paths, SSH, and raw TCP, and it is designed to outperform `rsync` in the workloads it targets.
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/README.md)

> - faster than `rsync` in its target workloads - not universally faster than `rsync`
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/README.md)

> - It uses fixed 128 KiB blocks, which works well for many in-place update   workloads.
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/README.md)

> ## [0.3.2] - 2026-03-18
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/CHANGELOG.md)

>   - 1 GiB full copy: `pxs` about `0.21s`, `rsync` about `0.64s`   - 1 GiB incremental with one 64 KiB change: `pxs` about `0.53s`, `rsync` about `1.05s`   - no-change metadata pass: `pxs` about `0.003s`, `rsync` about `0.046s`
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/CHANGELOG.md)

>   - 100 MiB aligned overwrite: `pxs` about `0.043s`, `rsync` about `0.136s`   - 100 MiB prepend-byte shift: `pxs` about `0.051s`, `rsync` about `0.985s`
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/CHANGELOG.md)

> time rsync -ah --inplace --no-whole-file --progress $SRC $DST_RSYNC
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/benchmark.sh)

> RSYNC_FLAGS=(--checksum --no-whole-file --inplace)
>
> — [github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/…](https://github.com/nbari/pxs/blob/3d9976f8357074bd902640dba4bcbf01dd10da53/local_pxs_vs_rsync.sh)

</details>
