# rs-git-fsmonitor

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A core.fsmonitor hook that asks Watchman which files changed so git status skips the full tree scan; one README run shows 0.129s down to 0.067s on a 30,737-file repo.

| | |
|---|---|
| **Beats** | git status with no core.fsmonitor hook (Git 2.16/2.17, scanning the whole working tree) |
| **Claimed result** | git status in a repository of 30737 files: 0.129s real (0.062s user, 0.268s sys) without the hook vs 0.067s real (0.030s user, 0.026s sys) with it. About 1.9x faster wall-clock (derived from page data) |
| **Workload** | git status on a clean working tree of 30,737 files |
| **Metric** | wall-clock time (time real), plus user and sys CPU time |
| **Measured** | 2018-05 |
| **Last commit** | 2025-02-03 |
| **Platforms** | macOS and Linux (wherever Watchman runs) |
| **Install** | brew tap jgavris/rs-git-fsmonitor https://github.com/jgavris/rs-git-fsmonitor.git && brew install rs-git-fsmonitor (or the Habitat package), then git config core.fsmonitor rs-git-fsmonitor |
| **Links** | [repository](https://github.com/jgavris/rs-git-fsmonitor) · [benchmark](https://github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea850088d47d5bc92625/README.md) |

## Verdict

The README's one before/after run shows git status going from 0.129s to 0.067s real time on a 30,737-file repository, so the hook does help, but the gain comes from Watchman rather than from Rust, it is not compared with Git's own Perl fsmonitor-watchman hook that does the same job, and Git now ships a built-in fsmonitor daemon that needs no hook or Watchman.

**Why tier C:** First-party README with raw time output from a single run; no hardware, OS, Git or Watchman version stated.

## Use it when

- You are on a Git version without the built-in fsmonitor daemon and want to use Watchman for faster git status in a large repository

## Skip it when

- Your Git has the built-in fsmonitor daemon (git config core.fsmonitor true), which needs no hook and no Watchman
- The repository is small enough that git status already takes well under a second
- You can't run the Watchman daemon

## How it is fast

Git calls the hook with the time of its last query, the hook asks the Watchman daemon (which tracks file-system events continuously) for files changed since then, and Git only re-stats those paths instead of every file in the working tree; being a compiled binary, the hook also avoids starting a Perl interpreter as Git's sample hook does.

## What it costs

- Requires Watchman running in the background
- File-system monitors can miss changes on network or virtual file systems

## Problems with the evidence

- A single before/after run on an unnamed machine; the 'before' already takes only 0.129s
- Not compared with Git's bundled fsmonitor-watchman Perl hook, which uses the same Watchman queries
- Git's built-in fsmonitor daemon now covers the same use case without a hook

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> λ find . -type f | wc -l    30737
>
> — [github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea8500…](https://github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea850088d47d5bc92625/README.md)

> real	0m0.129s user	0m0.062s sys	0m0.268s
>
> — [github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea8500…](https://github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea850088d47d5bc92625/README.md)

> real	0m0.067s user	0m0.030s sys	0m0.026s
>
> — [github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea8500…](https://github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea850088d47d5bc92625/README.md)

> The heavy lifting of this tool is handled by Facebook's `watchman` utilty
>
> — [github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea8500…](https://github.com/jgavris/rs-git-fsmonitor/blob/2ca1588caf8b3506e8e4ea850088d47d5bc92625/README.md)

> This daemon is built into Git so that no third-party tools are required.
>
> — [git-scm.com/docs/git-fsmonitor--daemon](https://git-scm.com/docs/git-fsmonitor--daemon)

</details>
