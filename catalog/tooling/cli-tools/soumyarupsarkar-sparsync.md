# sparsync (rsync-style sync over QUIC and io_uring)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Linux rsync alternative with its own QUIC daemon; 8x faster than rsync-over-SSH on no-change re-syncs of a 20 MB tree, but slower than rsync's daemon on first copies.

| | |
|---|---|
| **Beats** | rsync over SSH (rsync's daemon mode also measured); version not stated |
| **Claimed result** | March 7, 2026 (sparsync QUIC vs rsync over SSH, ms): initial 404 vs 582 (0.69x), no changes 29 vs 245 (0.12x), changed 52 vs 262 (0.20x). Versus rsync daemon: initial 396 vs 228 (1.74x), no changes 31 vs 137 (0.23x), changed 57 vs 156 (0.37x). sparsync over SSH stdio vs rsync over SSH: 1.74x (first), 1.98x (second), 1.96x (changed) |
| **Workload** | Syncing a generated tree of 1,000 4 KB files and eight 2 MB files (20,873,216 bytes) over localhost: initial copy, no-change re-sync, and re-sync after appending a line to 100 files |
| **Metric** | Median milliseconds (sparsync time divided by rsync time; below 1 is faster) |
| **Hardware** | A personal laptop (not specified) |
| **OS** | Linux (kernel 6.0+ recommended) |
| **Measured** | 2026-03-07 |
| **Last commit** | 2026-03-08 |
| **Platforms** | Linux only; client and server must run the same binary version |
| **Install** | cargo install sparsync |
| **Links** | [repository](https://github.com/soumyarupsarkar/sparsync) · [documentation](https://docs.rs/sparsync) · [benchmark](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md) |

## Verdict

The README's '30% faster on initial syncs and up to 10x faster on subsequent syncs' compares sparsync's own QUIC daemon against rsync tunnelled through SSH, on localhost with 1,008 files and 20 MB: 404 vs 582 ms initially, 29 vs 245 ms with no changes. Against rsync's unencrypted daemon the initial sync is 1.74-1.75x slower (396-402 vs 228-230 ms), and sparsync over SSH, the mode that matches 'rsync over SSH', is 1.74x to 1.98x slower than rsync in every phase. The repeat-sync gains are real but rest on a separate daemon and a single small dataset over loopback.

**Why tier C:** First-party medians of three to five runs from scripts in the repository, on an unnamed 'personal laptop' with no CPU, kernel or rsync version given.

## Use it when

- Repeated syncs of large trees of small files between Linux machines where you can run a daemon and open a UDP port

## Skip it when

- You can only use SSH: the project says it likely won't be faster than rsync then, and its SSH-stdio numbers are about 2x slower
- Mixed Mac and Linux machines, or anything needing rsync protocol compatibility

## How it is fast

A remote sparsync daemon speaks its own protocol over QUIC with mTLS, batches control messages and reuses long-lived streams, and the client scans, hashes and transfers in parallel stages on the Spargio io_uring runtime, so repeat syncs exchange little more than a quick-check of metadata.

## What it costs

- Requires running and enrolling a server daemon and opening UDP ports
- Strict version and endianness matching between client and server

## Problems with the evidence

- Loopback only, one 20 MB dataset, three to five runs
- The 'rsync over SSH' baseline pays for encryption and an SSH session that sparsync's QUIC path replaces with its own; against rsync's daemon the first sync is slower
- Experimental: the README says to test carefully before using it for important data

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In our current published benchmarks (involving lots of little files), `sparsync` is about **30% faster than rsync-over-SSH on initial syncs and up to 10x faster on subsequent syncs.**
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/README.md)

> The latest section (March 7, 2026) includes medians from repeated localhost-loopback runs on a personal laptop.
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/README.md)

> If you cannot use that deployment model, `sparsync` still supports SSH stdio transport, but likely won't be faster than plain `rsync`.
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/README.md)

> | Initial sync | 404 | 582 | 0.69x | | Second sync (no changes) | 29 | 245 | 0.12x | | Changed sync | 52 | 262 | 0.20x |
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> - `files=1008` - `bytes=20873216`
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> | Initial sync | 396 | 228 | 1.74x | | Second sync (no changes) | 31 | 137 | 0.23x | | Changed sync | 57 | 156 | 0.37x |
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> | Initial sync | 402 | 230 | 1.75x |
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> - `sparsync over SSH stdio`: `1.74x` (first), `1.98x` (second), `1.96x` (changed)
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> (`1000` files total, `4096` bytes each, random `/dev/urandom` payloads)
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

> (`8` files total, `2097152` bytes each, random `/dev/urandom` payloads)
>
> — [github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a66…](https://github.com/soumyarupsarkar/sparsync/blob/213ad2128b39873afe9b628a6681087ef833f645/BENCHMARKS.md)

</details>
