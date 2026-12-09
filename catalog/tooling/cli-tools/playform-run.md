# Run / InnKeeper (prun: run commands in matching directories)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `CC0-1.0 (license file; innkeeper releases up to 0.1.9 were MIT)` · 🟢 active

> Parallel "run this command in every directory containing X" tool that beat sequential find -execdir by 3.0x to 4.1x over hundreds of Git repositories.

| | |
|---|---|
| **Beats** | GNU find -iname .git -execdir <cmd> \; (sequential, one process per match) |
| **Claimed result** | Run -P .git -C 'ls' real 0m3.484s vs find -iname .git -execdir ls real 0m10.562s; Run -P .git -C 'git status' real 0m7.412s vs find ... -execdir git status real 0m30.352s. That is 3.0x and 4.1x (derived from page data) |
| **Workload** | Running ls or git status inside every directory containing .git across a developer tree with hundreds of Git repositories |
| **Metric** | wall-clock time (real) |
| **Hardware** | AMD Ryzen 5 5500 (6 cores), 32 GB DDR4, NVMe SSD |
| **OS** | Windows |
| **Measured** | 2024-02 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows, macOS, Linux |
| **Install** | cargo install prun (also published as innkeeper) |
| **Links** | [repository](https://github.com/PlayForm/Run) · [documentation](https://docs.rs/prun) · [benchmark](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md) |

## Verdict

The 3.0x (ls) and 4.1x (git status) speedups come from running the per-directory commands in parallel (-P) against find -execdir running them one after another, not from a faster walk; the obvious parallel baselines (find | xargs -P, fd -x, GNU parallel) were not measured. The reported user/sys time of 0.045 s/0.031 s for Run also excludes its child processes, so the CPU comparison with find is not meaningful.

**Why tier C:** First-party single runs with the hardware stated (Windows, Ryzen 5 5500, NVMe, 32 GB) but no tool versions, shell or repeated measurements; the commands are reproducible but the directory tree is private.

## Use it when

- You run the same command (git fetch, git status, cargo clean) across many repositories and want it concurrent with simple flags

## Skip it when

- Commands must run in order or would contend for the same resource
- You already use fd -x, xargs -P or GNU parallel, which give the same concurrency

## How it is fast

It walks the tree once with a parallel walker (with default excludes such as node_modules and target) and launches the commands concurrently with rayon and tokio, instead of find spawning one command at a time.

## What it costs

- Parallel commands interleave output and can overload I/O-heavy tools
- Fewer filtering options than find

## Problems with the evidence

- Baseline is sequential find -execdir; no parallel baseline was measured
- Single runs on Windows, where process creation is expensive and find is a Unix port; tool versions not stated
- The user/sys times reported for Run do not include its child processes
- The project has been renamed several times (Run, InnKeeper, prun) and the crate names differ

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The benchmarks below were performed on a Windows machine with an NVMe SSD and 6 core CPU (AMD Ryzen 5 5500) with 32 GB of DDR4 RAM, scanning a large developer directory with hundreds of Git repositories.
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

> <pre>Run -P .git -C 'ls'</pre> 		</td> 		<td> 			<pre>real    0m3.484s user    0m0.045s sys     0m0.031s</pre>
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

> <pre>Run -P .git -C 'git status'</pre> 		</td> 		<td> 			<pre>real    0m7.412s
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

> <pre>find -iname .git -execdir ls \;</pre> 		</td> 		<td> 			<pre>real    0m10.562s
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

> <pre>find -iname .git -execdir git status \;</pre> 		</td> 		<td> 			<pre>real    0m30.352s
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

> - `find` executes commands sequentially, one after another.
>
> — [github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662…](https://github.com/PlayForm/Run/blob/4188e628aea717bdc2d8e239289af8135c5662f0/README.md)

</details>
