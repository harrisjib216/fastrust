# gcs-rsync (Google Cloud Storage sync)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> An async Rust rsync for Google Cloud Storage that beat gsutil rsync 4.5x on one tiny 2021 sync; its no-change result is overstated and gsutil itself is now legacy.

| | |
|---|---|
| **Beats** | gsutil -m rsync -r, Google's Python Cloud Storage CLI (now marked legacy in favour of gcloud storage) |
| **Claimed result** | Bucket to folder, 215 objects / 50.3 KiB. First sync: gcs-rsync 2.2s/7MB vs gsutil 9.93s/47MB. No-change sync: summary 0.78s/8MB vs 2.18s/47MB, but the attached time output for gcs-rsync shows real 1.79. 4.5x on the first sync and 1.2x on the no-change sync using 1.79 s (derived from page data). |
| **Workload** | Syncing a 215-object, 50 KiB Cloud Storage prefix to a local folder, first with an empty folder and then with nothing changed |
| **Metric** | time and peak memory (maximum resident set size) |
| **OS** | Not stated (the /usr/bin/time -lp output is the BSD/macOS format) |
| **Toolchain** | cargo build --release --examples; rustc not stated |
| **Measured** | 2021-10 |
| **Last commit** | 2025-06-20 |
| **Platforms** | Any Tokio target; Docker image |
| **Install** | cargo add gcs-rsync (CLI: cargo install --example gcs-rsync gcs-rsync) |
| **Links** | [repository](https://github.com/cboudereau/gcs-rsync) · [documentation](https://docs.rs/gcs-rsync) · [benchmark](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md) |

## Verdict

One 2021 laptop run syncing 215 objects (50 KiB) from a bucket: the first sync took 2.2 s against 9.93 s for gsutil, using 7 MB of memory against 47 MB. The no-change summary says 0.78 s, but the timing output printed for it reads 1.79 s, which makes the gap 1.2x rather than 2.8x. Google now calls gsutil legacy and recommends gcloud storage, which was not measured.

**Why tier C:** First-party, a single run of each command with /usr/bin/time output, on an unnamed machine with a tiny bucket and no versions.

## Use it when

- You want a small static binary or a Rust library to mirror Cloud Storage prefixes

## Skip it when

- You can use gcloud storage rsync, Google's current, maintained tool, which this benchmark does not cover
- Large transfers, which were never benchmarked

## How it is fast

A native async client lists and transfers objects concurrently without gsutil's Python start-up, and skips unchanged files by comparing size and mtime before falling back to CRC32C.

## What it costs

- Size-and-mtime change detection can miss content changes that keep both

## Problems with the evidence

- The no-change summary (0.78 s) contradicts the printed timing (real 1.79)
- 215 objects totalling 50 KiB; start-up cost dominates
- Single runs from 2021 on an unnamed machine
- gsutil is now legacy and minimally maintained per Google

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> - gcs-rsync: 2.2s/7MB - gsutil: 9.93s/47MB
>
> — [github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085d…](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md)

> Operation completed over 215 objects/50.3 KiB.
>
> — [github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085d…](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md)

> - gcs-rsync: 0.78s/8MB - gsutil: 2.18s/47MB
>
> — [github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085d…](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md)

> real         1.79 user         0.13 sys          0.12
>
> — [github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085d…](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md)

> **winner**: gcs-rsync (due to size and mtime check before crc32c like gsutil does)
>
> — [github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085d…](https://github.com/cboudereau/gcs-rsync/blob/3819d5ffc6ff532614a672eb83085df780d10de2/README.md)

> Important: gsutil is not the recommended CLI for Cloud Storage.
>
> — [cloud.google.com/storage/docs/gsutil](https://cloud.google.com/storage/docs/gsutil)

> The gsutil tool is a legacy Cloud Storage CLI and minimally maintained.
>
> — [cloud.google.com/storage/docs/gsutil](https://cloud.google.com/storage/docs/gsutil)

</details>
