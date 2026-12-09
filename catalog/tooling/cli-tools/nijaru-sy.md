# sy (one-way file sync, against rsync)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Experimental rsync-style one-way sync tool: 1.1-11x faster than rsync on local warm-cache copies in its own table, but slower on fresh copies of directory-heavy trees and over pipes.

| | |
|---|---|
| **Beats** | rsync 3.5.2 (rsync -a for local copies; real client and agent over process pipes for the remote-style runs) |
| **Claimed result** | Local, warm cache, initial / delta / unchanged: large_file (102.4 MB) 7.3× / 7.4× / 11.2× faster on macOS APFS and 10.2× / 2.8× / 8.9× on Linux Btrfs; small_files (1,000 × 1 KiB) 2.5× / 2.2× / 3.5× and 1.1× / 3.4× / 5.4×; source_code initial on Btrfs 1.8× slower; deep_dirs initial 1.9× slower. Process-pipe push of 2,800 files at 30 ms added RTT: sy 2.772 s vs rsync 0.549 s |
| **Workload** | Generated trees (one 100 MB file, 505 mixed files, 1,000 x 1 KiB files, 5,000 x 5 KiB files in 200 dirs, a depth-10 tree) copied initially, after a delta, and unchanged; plus 698- and 2,800-file trees pushed to Btrfs and NTFS-3G through real client/agent pipes with added latency |
| **Metric** | wall time (local: mean of 5 iterations; process-pipe runs: medians of interleaved runs) |
| **Hardware** | Apple M3 Max (macOS APFS) and Intel Core i9-13900KF (Linux Btrfs); Fedora host for the NTFS-3G runs |
| **OS** | macOS and Linux (Fedora) |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux and macOS (Windows builds compile but do not synchronize) |
| **Install** | cargo install sy --locked |
| **Links** | [repository](https://github.com/nijaru/sy) · [documentation](https://docs.rs/sy) · [benchmark](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md) |

## Verdict

For local, warm-cache copies the README's table has sy 1.1-11x faster than rsync, but the biggest wins are on a single 102 MB file, where sy clones the file with APFS clonefileat or Btrfs FICLONE instead of copying bytes, and the figures come from earlier development builds rather than a release. On Btrfs, initial copies of directory-heavy trees were 1.8-1.9x slower than rsync, and over process pipes rsync was 2.4-5.7x faster than the current candidate on fresh copies of 698- and 2,800-file trees (derived from page data); rsync was also faster on the simulated-SSH small-file workload.

**Why tier C:** First-party. The benchmark script is in the repository, the rsync version and both machines are named, and the README reports its losses, but the local table was measured on unreleased development builds, no rustc version or build flags beyond the default release profile are given, and the process-pipe runs are medians of three to seven samples.

## Use it when

- Repeated local syncs between copy-on-write filesystems (APFS, Btrfs, XFS), where cloning and fast unchanged checks pay off
- You want rsync's command-line model with JSON output and verified, staged replacement

## Skip it when

- First copies of trees with many small files or directories, where rsync was faster in the README's own runs
- Remote syncs that must interoperate with rsync servers: sy does not speak rsync's wire protocol and needs its own agent on both ends
- Irreplaceable data: the README calls it experimental, pre-1.0 software

## How it is fast

Local copies use copy-on-write cloning (APFS clonefileat, Btrfs/XFS FICLONE) where the filesystem allows, which makes whole-file copies nearly free, and it parallelises scanning and transfer; unchanged runs compare metadata without rewriting.

## What it costs

- Not wire-compatible with rsync; both ends need matching sy binaries

## Problems with the evidence

- The local table comes from earlier development builds (b42ab10), not released binaries
- The large_file wins rely on copy-on-write cloning, which rsync does not do by default
- No rustc version or build flags stated; small sample counts

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> **Experimental software.** `sy` is pre-1.0 and still evolving;
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> Compared against `rsync 3.5.2` using scripts/benchmark.py (5 iterations, warm cache, archive-style copies, exact destination tree verified outside timing):
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | `large_file` (102.4 MB) | 20.1 / 20.3 / 4.9 ms (**7.3× / 7.4× / 11.2× faster**) | 7.8 / 28.6 / 5.3 ms (**10.2× / 2.8× / 8.9× faster**) |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | `small_files` (1,000 × 1 KiB) | 103.0 / 30.9 / 11.3 ms (**2.5× / 2.2× / 3.5× faster**) | 66.1 / 16.1 / 9.4 ms (**1.1× / 3.4× / 5.4× faster**) |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | `source_code` (5,000 × 5 KiB, 200 dirs) | 642.6 / 120.1 / 58.4 ms (**1.9× / 1.7× / 1.6× faster**) | 290.6 / 55.6 / 31.6 ms (1.8× slower / **2.1× / 2.4× faster**) |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | `deep_dirs` (100 files, depth 10) | — | 101.1 / 39.1 / 16.3 ms (1.9× slower / **1.3× / 3.0× faster**) |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> These figures are from earlier development builds (Linux: `b42ab10`), not measurements of the released binaries. Initial copies of directory-heavy trees were slower than `rsync` on Btrfs.
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> `rsync` still took about 0.23 s in both directions and was also faster on the small-file SSH workload.
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | 698 files, initial | 30 ms | 1.382 s | 1.054 s | 0.402 s | | 2,800 files, initial | 0 ms | 1.124 s | 1.093 s | 0.350 s | | 2,800 files, initial | 30 ms | 4.088 s | 2.772 s | 0.549 s |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> rsync was still considerably faster on initial copies.
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> uniform destinations cut Btrfs PUSH from 3.73 s to 2.06 s (rsync: 0.36 s).
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

> | Local sync | Supported | Root-confined staged atomic replacement; APFS `clonefileat` (≥64 KiB) and Btrfs/XFS `FICLONE` |
>
> — [github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/…](https://github.com/nijaru/sy/blob/6c4400cc2e6d2ec4eeb28050cd056530bc4024cb/README.md)

</details>
