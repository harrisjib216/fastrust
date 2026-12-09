# ffcnt (file counting on HDDs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🔴 abandoned

> A find/du replacement for spinning disks that walks directories in on-disk order; 3-4x faster than find | wc -l on cold HDDs in the author's runs.

| | |
|---|---|
| **Beats** | find -type f \| wc -l (GNU findutils) |
| **Claimed result** | Idle HDD, caches dropped, 826536 files: find -type f \| wc -l real 0m52.289s vs ffcnt --type f 0m17.072s and 0m13.311s with --prefetch; busy HDD: find 45m54.955s vs ffcnt 10m36.288s; about 3.1x, 3.9x and 4.3x (derived from page data) |
| **Workload** | Counting regular files in a tree at least two levels deep with a branching factor of 256 on hard disks, after dropping the page cache |
| **Metric** | Wall-clock time (real) |
| **Hardware** | HDDs (model not stated) |
| **OS** | Linux, ext4 |
| **Measured** | 2017-01-27 |
| **Last commit** | 2021-03-18 |
| **Platforms** | Linux; the speedup needs a filesystem with directory fiemap support (ext4) |
| **Install** | cargo install ffcnt |
| **Links** | [repository](https://github.com/the8472/ffcnt) · [documentation](https://docs.rs/crate/ffcnt) · [benchmark](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md) |

## Verdict

On a cold-cache HDD with 826,536 files, ffcnt counted in 17.1 s (13.3 s with --prefetch) against 52.3 s for find piped to wc, and on a busy system in 10m36s against 45m55s. Ordering directory reads by their physical disk location is a sound way to cut seek time on spinning disks; the README limits the claim to HDDs with ext4-style fiemap support and says other filesystems gain nothing.

**Why tier C:** First-party single runs with the commands shown, but no disk model, kernel or find version, and the author calls it unscientific.

## Use it when

- Counting, listing or summing sizes of millions of files on ext4 hard disks with a cold cache

## Skip it when

- SSDs or NVMe, where seek order hardly matters
- Filesystems without directory fiemap support, where the README says it gains nothing over find
- Warm caches

## How it is fast

Through the platter-walk crate it asks the filesystem for each directory's physical extents with the FIEMAP ioctl and visits directories and inodes sorted by disk offset, turning random seeks into mostly sequential reads; --prefetch also reads directory blocks from the block device ahead of time.

## What it costs

- Linux only
- --prefetch needs read access to the block device (sudo in the README)
- GPL-3.0

## Problems with the evidence

- Single unscientific runs from January 2017
- In the busy-system run ffcnt was given no --type filter while find used -type f, and file counts differ because of concurrent writes
- Disk, kernel and find versions not stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> `ffcnt --type f` replaces `find -type f | wc -l`
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> Incompatible filesystems will work but gain no speedup over `find`.
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> time find /tmp/foo/ -type f | wc -l 826536  real	0m52.289s
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> time ffcnt /tmp/foo/ --type f files: 826536  real	0m17.072s
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> time sudo ffcnt /tmp/foo/ --prefetch --type f files: 826536  real	0m13.311s
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> time ffcnt .  4411262  real	10m36.288s
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> time find . -type f | wc -l 4412101  real	45m54.955s
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

> Both tests were performed on HDDs with a directory structure of at least 2 nesting levels and a branching factor of 256
>
> — [github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b…](https://github.com/the8472/ffcnt/blob/33a4ae003a4bfc18d954e54f344022f98060b5b2/README.md)

</details>
