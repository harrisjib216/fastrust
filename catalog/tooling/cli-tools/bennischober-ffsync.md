# ffsync (chunk-level sync of big files over fast links)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Content-defined-chunking file sync with a parallel BLAKE3 scan, claiming ~3.8x rsync's cold start from one approximate run.

| | |
|---|---|
| **Beats** | rsync 3.1.3 |
| **Claimed result** | 72.7 GiB file: rsync 3.1.3 ~15 min (~85 MB/s) vs ffsync scan ~242 s (~320 MB/s), ~3.8x faster cold start |
| **Workload** | Cold-start scan of a 72.7 GiB file on a SATA SSD before transfer |
| **Metric** | cold-start time |
| **Hardware** | SATA SSD (~550 MB/s); CPU not stated |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Linux, Windows (prebuilt); TCP or QUIC transport |
| **Install** | cargo install ffsync |
| **Links** | [repository](https://github.com/bennischober/ffsync) · [documentation](https://docs.rs/ffsync) · [benchmark](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md) |

## Verdict

The headline '~3.8x faster cold start' is one approximate development measurement on a 72.7 GiB file (rsync ~15 min against ~242 s for ffsync's parallel BLAKE3 scan), with no machine beyond 'SATA SSD' and no published run. The repository's own head-to-head runs rsync 3.1.3 under WSL reading fixtures through /mnt/c, and on its 32 MiB modified-file test rsync's delta sent 667 KiB where ffsync's 256 KiB chunks send 4.79% of the file. The scan-parallelism argument is plausible, but the speed claim is not reproducibly documented.

**Why tier D:** First-party, approximate figures (~) from one development run with no hardware, OS or toolchain detail; the published harness numbers are page-cache-resident 32 MiB fixtures.

## Use it when

- Repeatedly syncing very large files over LAN-speed (1-10 GbE) links, where the scan dominates

## Skip it when

- Slow links, where transfer dominates and rsync is fine
- Small localized edits where bytes on the wire matter (rsync's finer blocks send less)

## How it is fast

Memory-maps files and hashes FastCDC chunks with BLAKE3 on all cores instead of rsync's single-threaded rolling checksum, overlaps scanning with transfer, and skips unchanged files by metadata on warm runs.

## What it costs

- 256 KiB average chunks send more bytes than rsync for small edits

## Problems with the evidence

- Approximate single-run figures with no machine details
- Repository head-to-head ran rsync under WSL through /mnt/c
- Published harness numbers use 32 MiB page-cache-resident fixtures

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured during development on a 72.7 GiB file (SATA SSD, ~550 MB/s):
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md)

> | rsync 3.1.3 | ~15 min | ~85 MB/s (single core) |
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md)

> | ffsync scan | ~242 s | ~320 MB/s (disk-bound, all cores) |
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md)

> That is a **~3.8x faster cold start**
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md)

> delta algorithm (`--no-whole-file` via WSL, same fixtures) sent **667 KiB**
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/README.md)

> First real head-to-head numbers, from the bench harness (`--rsync`, via WSL: Ubuntu 20.04, rsync 3.1.3, reading fixtures through `/mnt/c`).
>
> — [github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b…](https://github.com/bennischober/ffsync/blob/898ea360cdc14b996c71c1c52ce869b3c360b506/evaluation/rsync.md)

</details>
