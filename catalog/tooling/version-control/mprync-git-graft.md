# git-graft (copy-on-write checkouts, against git worktree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Gives each coding agent its own repository via copy-on-write clones: 17% faster than git worktree to a usable checkout on Homebrew, 3.1x with node_modules, 99% less disk.

| | |
|---|---|
| **Beats** | git worktree add (Git 2.56.0), plus npm ci in each checkout where dependencies are needed |
| **Claimed result** | macOS arm64, APFS, Git 2.56.0, Homebrew/brew: first checkout + first git status 454 ms vs 550 ms for git worktree add; later checkout + status 321 ms vs 383 ms; first git status 26–28 ms vs 99–100 ms. Ready to test with node_modules 237 ms vs 742 ms (3.1 times). 50-file repo first checkout 98 ms vs 21 ms; 30,000 files 2.13 s vs 2.74 s. Disk per checkout 0.29 MiB vs 28.55 MiB |
| **Workload** | Creating a new checkout of Homebrew/brew (3,318 files, 166 symlinks) and running git status in it; a React/Vite project with an 88 MB node_modules; synthetic repositories of 50 to 30,000 files |
| **Metric** | wall time (median of 10 or 16 paired rounds), APFS data extents |
| **Hardware** | Apple silicon Mac, model not stated |
| **OS** | macOS (APFS) |
| **Toolchain** | Git 2.56.0; git-graft release build |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | macOS, Linux and Windows; disk savings need a cloning filesystem (APFS, Btrfs, XFS) |
| **Install** | cargo install git-graft |
| **Links** | [repository](https://github.com/mprync/git-graft) · [documentation](https://docs.rs/git-graft) · [benchmark](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md) |

## Verdict

The claims are modest and measured with care: on Homebrew/brew (3,484 entries) a first checkout plus first git status took 454 ms against 550 ms for git worktree, and a checkout ready to test with shared node_modules 237 ms against 742 ms (3.1x), with 99% less disk per checkout. The project's own tables show git worktree is faster on repositories under a few thousand files (21 ms vs 98 ms at 50 files), and the 3.1x replaces an npm install with sharing a prepared one.

**Why tier C:** First-party; harness scripts and raw samples are in the repository and arms were interleaved over 10-16 rounds, but the Mac model is not named and the host was loaded (load average 4-9).

## Use it when

- Several agents or tasks each need an isolated checkout of a large repository at once
- Checkouts that need node_modules or other dependency trees, which it can share instead of reinstalling

## Skip it when

- Small repositories (under about two thousand files), where git worktree add is faster
- ext4 or NTFS, where there is no copy-on-write and each graft gets full copies

## How it is fast

It clones the working files and Git packs with the filesystem's copy-on-write (APFS clonefile, reflinks on Btrfs and XFS) instead of inflating and writing every file, and writes a fresh index that matches them, so the first git status does not rehash the tree. Dependency directories such as node_modules are attached the same way instead of reinstalled.

## What it costs

- About 100 ms of fixed set-up per graft
- Requires a copy-on-write filesystem for the disk savings

## Problems with the evidence

- Measured on a loaded Mac; the README says single runs vary by tens of milliseconds
- The 3.1x compares sharing a prepared node_modules with running npm ci
- A graft is a separate repository, not a linked worktree: branches and stashes are not shared

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Medians on macOS with APFS. In a very small repository, under about two thousand files, a worktree is still a little quicker to create, but you save the disk either way.
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/README.md)

> Homebrew/brew at `bc63375ac3a4` has 3,484 tracked entries: 3,318 regular files and 166 symbolic links. Measured on macOS arm64, APFS, Git 2.56.0, with the release build.
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> | First `git status` in the new checkout | 352–366 ms | **26–28 ms** | 99–100 ms | | First checkout + first `git status` | 892 ms | **454 ms** | 550 ms | | Later checkout + first `git status` | 768 ms | **321 ms** | 383 ms |
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> Other processes kept the host's load average between 4 and 9, so a single run can vary by tens of milliseconds; the paired medians are the comparison to use.
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> | 50 files, first checkout | 98 ms | 21 ms |
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> | 30,000 files, later checkout | **2.13 s** | 2.74 s |
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> | `git worktree add`, then `npm ci` | 85.38 MiB | 742 ms | | `git graft add`, with the install shared once by `git graft deps share` | **0.16 MiB** | **237 ms** |
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> so it costs 99.8% less disk and the checkout is ready 3.1 times sooner.
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

> | `git worktree add` | 28.55 MiB | 28.55 MiB | 28.55 MiB | | git-graft | **0.31 MiB** | **0.29 MiB** | **0.29 MiB** |
>
> — [github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a37…](https://github.com/mprync/git-graft/blob/bc8de4c275693426286fb5effad0d16a370de02d/docs/benchmarks.md)

</details>
