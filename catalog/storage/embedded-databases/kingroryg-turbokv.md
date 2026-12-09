# TurboKV (async embedded LSM key-value store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> An async embedded LSM key-value store whose crash-recoverable mode ingests about 2-4.5x more keys per second than fjall in the authors' write benchmark on an Apple M4.

| | |
|---|---|
| **Beats** | fjall 2.11.2 with Buffer durability (an embedded LSM store in pure Rust) and redb 2.6.3 with Eventual durability |
| **Claimed result** | Keys acknowledged per second, TurboKV Durable vs fjall Buffer: sequential fill 1,774,574 vs 485,252; random fill 906,806 vs 456,924; overwrite 929,340 vs 446,733; 100-key batches 2,277,031 vs 511,600; 1,000-key batches 2,380,390 vs 572,671 (2.0x-4.5x, derived from page data). Fast mode (no WAL): 2,989,537 sequential and 3,856,202 in 100-key batches. redb Eventual: 1,397 single-key sequential, 134,636 in 1,000-key batches |
| **Workload** | 200,000 deterministic 20-byte keys with 400-byte values (84 MB, above the 64 MiB memtable) written by one caller as single-key transactions or atomic batches, with compression and block cache off and the OS page cache not cleared; three repetitions. |
| **Metric** | acknowledged keys per second (write throughput) |
| **Hardware** | Apple M4 (Mac16,1), 32 GiB RAM, APFS |
| **OS** | macOS 15.3.2 (24D81) |
| **Toolchain** | rustc 1.88.0; release build with -C target-feature=+aes,+neon |
| **Measured** | 2026-08-29 |
| **Last commit** | 2026-08-29 |
| **Platforms** | x86_64 with AES and SSE2, AArch64 with AES and NEON |
| **Install** | cargo add turbokv (with tokio); build with RUSTFLAGS enabling the AES target feature |
| **Links** | [repository](https://github.com/kingroryg/turbokv) · [documentation](https://docs.rs/turbokv) · [benchmark](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md) |

## Verdict

On the published write workloads TurboKV's Durable mode (a WAL record without a sync per write, the same crash boundary as fjall's Buffer mode) acknowledges 2.0-4.5x as many keys per second as fjall, and its no-WAL Fast mode more; the redb rows are not like for like because redb issues a macOS barrier per transaction, which the README says itself. Only writes from one caller were measured.

**Why tier A:** First-party, but the harness is in benchmarks/, the README states the machine, OS, filesystem, rustc 1.88.0, the protocol and the durability boundary of each mode, and raw repetitions are committed as JSON and text reports.

## Use it when

- Write-heavy embedded storage in an async Rust service that can accept process-crash (not power-loss) durability by default
- Bulk loading through atomic batches

## Skip it when

- Several processes need the same data directory: one open handle owns it exclusively
- Targets without hardware AES, which its Bloom-filter format requires
- Read-heavy workloads, which were not benchmarked
- Memory-tight hosts: each preset reserves a 64 MiB memtable and a 64 MiB block cache

## How it is fast

An LSM tree with a 64 MiB memtable, a WAL that is written but not synced per write in the default mode, atomic batches that amortise each WAL record, and AES-hardware-hashed Bloom filters; the Fast mode drops the WAL entirely.

## What it costs

- Must call close() for a clean shutdown; dropping the handle is not enough
- Requires the AES target feature at build time

## Problems with the evidence

- Writes only, from a single caller, on one Apple M4; no reads, scans or mixed workloads
- The Durable mode survives a process crash, not power loss; its Paranoid (synced) mode manages 210-226 single-key writes per second
- redb's single-key rows include a per-transaction macOS F_BARRIERFSYNC and are context, not a like-for-like comparison
- Version 0.6, pre-1.0 storage engine; the dev.to review quoted earlier numbers that the README has since replaced

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The benchmark used TurboKV 0.6.0, fjall 2.11.2, and redb 2.6.3 over three repetitions. Throughput is acknowledged keys per second; higher is better.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> | Sequential fill (1 key/txn) | 2,989,537 | 1,774,574 | 213 | 485,252 | 1,397 (macOS barrier/txn) | | Random fill (1 key/txn) | 1,217,087 | 906,806 | 226 | 456,924 | 1,549 (macOS barrier/txn) | | Overwrite (1 key/txn) | 1,278,894 | 929,340 | 210 | 446,733 | 1,516 (macOS barrier/txn) | | Sequential batch (100 keys/txn) | 3,856,202 | 2,277,031 | 20,670 | 511,600 | 80,197 | | Sequential batch (1,000 …
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> Fast disables the WAL. Durable writes a recoverable WAL record without syncing each acknowledgement to persistent storage.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> Protocol: 200,000 deterministic 20-byte keys, 400-byte values (84 MB logical input, above the 64 MiB memtable), one caller, atomic batches where shown, compression and block cache disabled, and an uncleared OS page cache.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> its single-key rows are therefore architectural context rather than a like-for-like durability claim.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> Measured across 2026-08-28–29 with an Apple M4 (`Mac16,1`), 32 GiB RAM, macOS 15.3.2 (24D81), APFS, and rustc 1.88.0.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> targets with `RUSTFLAGS="-C target-feature=+aes,+neon"`.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

> One open `Db` or `Engine` exclusively owns its data directory.
>
> — [github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17b…](https://github.com/kingroryg/turbokv/blob/5706b6ba02d86ff40d950276cfc4cf17bcd3a871/README.md)

</details>
