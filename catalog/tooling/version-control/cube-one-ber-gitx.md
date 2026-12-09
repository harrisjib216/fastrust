# GitX (Git replacement with lazy workspaces and a zero-clone server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Rust` · `LicenseRef-Glassbox-1.0` · 🟢 active

> Rust version-control system with lazy workspaces and a server that answers grep and diff without a clone; its 25x to 344x wins over git compare a warm server query with a full clone.

| | |
|---|---|
| **Beats** | git: git worktree add, and git clone followed by git grep or git diff |
| **Claimed result** | 250-file repo, debug build: git worktree add 757 ms (8,000 files written) vs LazyWorkspace 2.91 ms ('260x+ faster'); git clone + git grep 465.4 ms vs warm TrigramIndex 1.35 ms ('344x faster'); git clone + git diff 468.0 ms vs server /diff 18.0 ms ('25.9x faster'). |
| **Workload** | A synthetic 250-file monorepo with two commits served by GitX's local server: 32 parallel workspaces, and finding a string or a diff either by cloning with git or by querying the server |
| **Metric** | wall time (ms) |
| **OS** | Linux |
| **Toolchain** | debug build |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux; a TypeScript/WASM SDK |
| **Install** | cargo build -p gitx-cli from a clone |
| **Links** | [repository](https://github.com/cube-one-ber/gitx) · [documentation](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/README.md) · [benchmark](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/README.md) |

## Verdict

The '344x' and '25.9x' rows time a full git clone over HTTP plus git grep or diff against a query to GitX's already-running server with a warm in-memory trigram index, and the '260x+' row compares git worktree add writing 8,000 files with a lazy workspace that writes none; none compares the same work, and the README says the numbers come from a debug build on a 250-file synthetic repository.

**Why tier C:** First-party; the harness (crates/gitx-sim/src/bench.rs) is public, but there is no hardware, OS detail or git version, and the build was a debug build.

## Use it when

- You are exploring alternative VCS designs for agents that need many cheap workspaces

## Skip it when

- You want a faster git for the same operations; the benchmark does not measure that
- You need an open-source licence; GitX uses its own Glassbox License

## How it is fast

It avoids work rather than doing the same work faster: workspaces are lazy or in-memory views instead of checked-out files, and grep and diff run on the server against a cached trigram index so the client never clones.

## What it costs

- Requires running GitX's server and adopting its storage model, with a bridge back to Git
- A 0.1.0 project under a custom licence

## Problems with the evidence

- Baselines include git clone over HTTP; GitX's side is a query to a warm, already-running server
- git worktree add writes 8,000 files while the lazy workspace writes none
- Debug build, 250 synthetic files, no hardware or git version stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured on Linux (250-file repo, debug build):
>
> — [github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19…](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/README.md)

> | **32x Parallel Workspaces** | `git worktree add`: 757 ms (8,000 files written) | `LazyWorkspace`: **2.91 ms** (0 files written) / `MemVfs`: **<0.01 ms** | **260x+ faster** |
>
> — [github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19…](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/README.md)

> | **Zero-Clone Server `/grep`** | `git clone` + `git grep`: 465.4 ms | Warm `TrigramIndex`: **1.35 ms** (zero clone) | **344x faster** | | **Zero-Clone Server `/diff`** | `git clone` + `git diff`: 468.0 ms | Server `/diff`: **18.0 ms** (zero clone) | **25.9x faster** |
>
> — [github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19…](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/README.md)

> // 3A. Baseline Git: full `git clone http://...` + `git grep` + `git diff HEAD~1 HEAD`
>
> — [github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19…](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/crates/gitx-sim/src/bench.rs)

> The Glassbox License — Version 1.0
>
> — [github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19…](https://github.com/cube-one-ber/gitx/blob/f12dacb51a777af618de7aab7b88e1b19aaf0f67/LICENSE)

</details>
