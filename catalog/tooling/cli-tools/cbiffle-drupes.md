# drupes (duplicate file finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> Parallel BLAKE3 duplicate-file finder: 3-8x faster than fdupes and rmlint with a cold cache and up to 22x warm, partly by skipping byte-for-byte checks.

| | |
|---|---|
| **Beats** | fdupes (C) and rmlint (C), versions not stated |
| **Claimed result** | Cold cache, 14G of git repos / 15G of photos: drupes 2.522s / 0.398 vs fdupes 19.322 s / 3.144 s and rmlint 9.513 s / 1.341 s; warm cache: 0.716 s / 0.098 s vs fdupes 3.134 s / 2.131 s and rmlint 2.206 s / 0.865 s; README: 1.7 - 7.9x cold, 2.5-22x warm |
| **Workload** | Finding all duplicate files in 14 GB of git repositories and 15 GB of photos, with the filesystem cache dropped before each run and with it warm. |
| **Metric** | wall time |
| **Hardware** | Ryzen 7840HS laptop with NVMe SSD (per the author's launch thread) |
| **OS** | Linux |
| **Measured** | 2024-10 |
| **Last commit** | 2024-10-18 |
| **Platforms** | Any platform with a Rust toolchain |
| **Install** | cargo install --path . from a checkout (not published on crates.io) |
| **Links** | [repository](https://github.com/cbiffle/drupes) · [benchmark](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn) |

## Verdict

On 14 GB of git repositories and 15 GB of photos, drupes took 2.522 s and 0.398 s with a cold page cache against 19.322 s and 3.144 s for fdupes and 9.513 s and 1.341 s for rmlint, and 0.716 s and 0.098 s warm against 3.134 s and 2.131 s (fdupes) and 2.206 s and 0.865 s (rmlint): 3.1x to 22x (derived from page data), so the README's own '1.7 - 7.9x' and '2.5-22x' ranges are if anything conservative. Part of the fdupes gap is work skipped: drupes trusts BLAKE3 instead of comparing bytes, which the author's thread says roughly doubles its time when turned on, and it uses every core.

**Why tier C:** First-party; two datasets, cold and warm cache, but single timings, no tool versions, and the hardware only in the author's launch thread.

## Use it when

- Deduplicating large trees on SSDs or other random-access storage
- A quick multi-core replacement for fdupes in scripts

## Skip it when

- Optical media, tape or slow spinning disks, where the README says it performs poorly
- You need fdupes' interactive UI or byte-exact checks by default

## How it is fast

Hashes in parallel on all cores with BLAKE3, skips files whose size is unique, hashes only the start of a file first and stops if that prefix is unique, and trusts the hash instead of comparing duplicates byte for byte.

## What it costs

- Relies on BLAKE3 collision resistance unless --paranoid is given
- Saturates all cores and the disk queue while it runs

## Problems with the evidence

- fdupes compares bytes by default; drupes only does with --paranoid
- Single runs on one laptop; tool versions not stated
- The README's stated ranges don't match its tables (the tables give 3.1x to 22x)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In a very conservative test, where I drop the entire system's filesystem cache before measuring (to ensure that reads are coming from disk and not memory), `drupes` is 1.7 - 7.9x faster than the other tools I use:
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> | Tool | 14G of git repos | 15G of photos |
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> | fdupes | 19.322 s | 3.144 s | | rmlint | 9.513 s | 1.341 s | | **drupes** | 2.522s | 0.398 |
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> this case the gap widens to 2.5-22x (larger files make the gap larger):
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> | fdupes | 3.134 s | 2.131 s | | rmlint | 2.206 s | 0.865 s | | **drupes** | 0.716 s | 0.098 s |
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> `drupes` trusts BLAKE3 to be collision-resistant, so it doesn't need to do    byte-for-byte comparisons of files it's already hashed.
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> In particular, `drupes` does not perform well on CDs, DVDs, floppies, or tape.
>
> — [github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9…](https://github.com/cbiffle/drupes/blob/ebef7d5a6a4996f568bb064e1bdcf1c976d9cdc3/README.mkdn)

> my tool: 0.181s.
>
> — [hachyderm.io/api/v1/statuses/113320848972250123](https://hachyderm.io/api/v1/statuses/113320848972250123)

> Turning on optional byte-for-byte comparisons, in case you've found the first real-world blake3 collision, ups it to 0.379s.
>
> — [hachyderm.io/api/v1/statuses/113320848972250123](https://hachyderm.io/api/v1/statuses/113320848972250123)

> This is on my laptop; Ryzen 7840HS with an NVMe disk on Linux.
>
> — [hachyderm.io/api/v1/statuses/113320997854073466](https://hachyderm.io/api/v1/statuses/113320997854073466)

</details>
