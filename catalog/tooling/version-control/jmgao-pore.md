# pore

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> A Rust reimplementation of Android's repo tool; the author's recording shows status about 13x faster than repo on an NDK tree.

| | |
|---|---|
| **Beats** | Google's repo tool (Python) for managing Android's multi-repository checkouts |
| **Claimed result** | README: tree-wide operations such as status and sync are up to 10 times faster, and a fresh checkout takes on the order of one minute instead of tens of minutes. Recording: pore status 0.624 and 0.625 s total vs repo status 8.122 and 8.063 s. About 13x for status (derived from page data). |
| **Workload** | repo/pore status on an Android NDK checkout, clean and with three touched files |
| **Metric** | wall-clock time (shell time total) |
| **OS** | GNU/Linux (recording metadata) |
| **Measured** | 2019 |
| **Last commit** | 2025-05-06 |
| **Platforms** | Linux, macOS and Windows (CI matrix); used mainly on Linux for AOSP |
| **Install** | cargo install pore |
| **Links** | [repository](https://github.com/jmgao/pore) · [benchmark](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc) |

## Verdict

The linked recording backs the status claim (0.62 s vs 8.1 s, about 13x, on an NDK checkout), but it is one run of one command on one tree; sync is not measured, and the one-minute fresh checkout comes from always using a local mirror, which repo can also do with --reference.

**Why tier C:** First-party README plus the author's terminal recording with shell time output; the machine, tree size and versions are not stated.

## Use it when

- You work in Android or other repo-managed multi-repository trees and status or sync latency is a bottleneck

## Skip it when

- You depend on repo features or hooks that pore does not implement
- Your team's tooling assumes repo's exact on-disk layout

## How it is fast

It works on the projects of a tree in parallel (one job per CPU by default) and computes status in-process with libgit2 (git2 statuses) rather than running git commands project by project from Python; it also keeps a shared mirror so new checkouts fetch objects locally.

## What it costs

- A reimplementation that can lag repo's behaviour and manifest features
- Keeps a mirror of every project on disk (~/.pore by default)

## Problems with the evidence

- Only status is shown in the recording; the sync and checkout claims have no published measurement
- The fresh-checkout comparison is mirror versus no mirror; repo with --reference narrows it
- Single recording on an unstated machine; repo's user time is near zero because its work runs in child processes, so only the total is comparable

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> with a focus on performance. Tree-wide operations such as `status` and `sync` are up to [10 times faster](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc) in pore.
>
> — [github.com/jmgao/pore/blob/348909bd539e3a007e4775da2f82d81e012c209f…](https://github.com/jmgao/pore/blob/348909bd539e3a007e4775da2f82d81e012c209f/README.md)

> a fresh checkout of a new tree takes on the order of one minute, instead of tens of minutes.
>
> — [github.com/jmgao/pore/blob/348909bd539e3a007e4775da2f82d81e012c209f…](https://github.com/jmgao/pore/blob/348909bd539e3a007e4775da2f82d81e012c209f/README.md)

> pore status  0.78s user 0.84s system 260% cpu 0.624 total
>
> — [asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt)

> pore status  0.79s user 0.86s system 264% cpu 0.625 total
>
> — [asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt)

> repo status  0.05s user 0.00s system 0% cpu 8.122 total
>
> — [asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt)

> repo status  0.04s user 0.02s system 0% cpu 8.063 total
>
> — [asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt](https://asciinema.org/a/2kSTE803umfAQQR9SR7GP8rCc.txt)

</details>
