# gitui (terminal UI for Git)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust terminal Git client whose README claims it loaded the Linux history 2.4x faster than lazygit and in 15x less memory, from a single May 2020 run.

| | |
|---|---|
| **Beats** | lazygit (Go) and tig (C), the other terminal Git clients, in their May 2020 versions |
| **Claimed result** | Loading the log of the Linux repository (~900k commits): gitui 24 s and 0.17 GB (170 mb on the slide), lazygit 57 s and 2.6 GB, tig 4 m 20 s and 1.3 GB. About 2.4x faster than lazygit and 10.8x faster than tig, with 15x and 7.6x less memory (derived from page data). Binary size in the current README: gitui 10 MB, lazygit 25 MB, tig 0.6 MB (1.4 MB and 16 MB in 2020). |
| **Workload** | Opening each client on a clone of torvalds/linux (over 900k commits) and loading the whole commit log, timing it and noting peak memory, binary size, freezes and crashes |
| **Metric** | time and memory |
| **Measured** | 2020-05 |
| **Last commit** | 2026-10-06 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install gitui --locked (or brew install gitui, or a release binary) |
| **Links** | [repository](https://github.com/gitui-org/gitui) · [documentation](https://docs.rs/crate/gitui) · [benchmark](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/README.md) |

## Verdict

The README's table (24 s and 0.17 GB for gitui against 57 s and 2.6 GB for lazygit and 4 m 20 s and 1.3 GB for tig, loading the whole Linux history) comes from a single run for a May 2020 meetup talk, with gitui at 0.2.x and no versions, machine or method given. Only the binary-size column has been updated since (in 2024). lazygit now loads 300 commits at first and the rest on scroll, so loading all 900k commits is no longer what it does by default.

**Why tier C:** First-party numbers from the author's meetup slides, copied into the README; no hardware, tool versions, commands or scripts are published.

## Use it when

- You browse or search the history of very large repositories in a terminal and want the UI to stay responsive while it loads
- You want a single native binary for staging hunks and lines, stashing and committing from the terminal

## Skip it when

- You pick a client for speed on this table alone: it is from 2020, and lazygit now loads only the first 300 commits up front
- You rely on features gitui lacks, such as interactive rebase (on its road map) or git-lfs and sparse repositories (listed as limitations)

## How it is fast

Git work runs in background threads (the asyncgit crate) so the UI never blocks, and the log view first collects commit ids, walking history in batches of 3,000. It used libgit2 through git2 and now uses gitoxide for the unfiltered log walk and tags.

## What it costs

- Fewer features than lazygit, for example no interactive rebase yet
- Links both libgit2 (git2) and gitoxide, which makes the binary larger than tig's

## Problems with the evidence

- One run for a May 2020 meetup talk with gitui 0.2.x; no machine, OS, tool versions, commands or measurement method are given
- The README's binary-size column was updated in August 2024 (1.4 to 10 MB for gitui, 16 to 25 MB for lazygit) but the time and memory columns were not rerun
- lazygit now loads 300 commits at first and the rest when the user scrolls near the end, so the full-history load in the table is no longer its default behaviour
- The freezes and crashes columns are qualitative ('soso' on the slide became 'Sometimes' in the README)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> I compared `lazygit`,`tig` and `gitui` by parsing the entire Linux git repository (which contains over 900k commits):
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/README.md)

> |           | Time       | Memory (GB) | Binary (MB) | Freezes   | Crashes   | | --------- | ---------- | ----------- | ----------- | --------- | --------- | | `gitui`   | **24 s** ✅ | **0.17** ✅  | 10         | **No** ✅  | **No** ✅  | | `lazygit` | 57 s       | 2.6         | 25          | Yes       | Sometimes | | `tig`     | 4 m 20 s   | 1.3         | **0.6** ✅   | Sometimes | **No** ✅  |
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/README.md)

> | `gitui`   | **24 s** ✅ | **0.17** ✅ | 1.4         | **No** ✅ | **No** ✅ | | `lazygit` | 57 s        | 2.6         | 16          | Yes       | Sometimes |
>
> — [github.com/gitui-org/gitui/blob/5c29571515d61139057e84a211dc8dea45e…](https://github.com/gitui-org/gitui/blob/5c29571515d61139057e84a211dc8dea45e601c3/README.md)

> retro terminal presentation of [gitui](https://github.com/extrawurst/gitui) at @RustBerlin meetup May 2020
>
> — [github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e9814…](https://github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e981494c718b0e1fd4381f84/README.md)

> * reflog of torvalds/linux * ~900k commits
>
> — [github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e9814…](https://github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e981494c718b0e1fd4381f84/compare/comparison-03.md)

> |time| 57s | 4m 20s |**24s** | mem |2.6 gb|1.3 gb| **170 mb**
>
> — [github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e9814…](https://github.com/extrawurst/gitui-presentation/blob/ccb20c98971c4df5e981494c718b0e1fd4381f84/compare/comparison-03.md)

> static LIMIT_COUNT: usize = 3000;
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/asyncgit/src/revlog.rs)

> gix = { version = "0.84.0"
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/asyncgit/Cargo.toml)

> interactive rebase ([#32](https://github.com/gitui-org/gitui/issues/32))
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/README.md)

> no git-lfs support (see [#2812](https://github.com/gitui-org/gitui/issues/2812))
>
> — [github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f21867182…](https://github.com/gitui-org/gitui/blob/d7214eccb3cac52ce3f8d9ca18f218671821eeee/README.md)

> // The number of commits that the commits and sub-commits views load at first, // to keep things fast. They load the rest when the user scrolls near the end. const commitLimit = 300
>
> — [github.com/jesseduffield/lazygit/blob/b7ffecd6d5741c50166137a89462d…](https://github.com/jesseduffield/lazygit/blob/b7ffecd6d5741c50166137a89462d904cd8bb1ab/pkg/gui/controllers/helpers/refresh_helper.go)

</details>
