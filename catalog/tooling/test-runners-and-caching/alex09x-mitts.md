# Mitts (Rust build system with a shared build cache)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Test runners and build caching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Cargo-compatible Rust build system with a machine-wide content-addressed cache; 12 worktrees of the median project build in 3.8 s vs 32 s with cargo, though cold builds are slower.

| | |
|---|---|
| **Beats** | Plain cargo build, and cargo with sccache 0.17.0, on the same projects and worktrees |
| **Claimed result** | Median project on macOS (M2 Ultra), cargo / cargo + sccache / Mitts: 12 worktrees 32 s / 31 s / 3.8 s; a second clean worktree 1.7 s / 1.6 s / 79 ms; a branch hop 627 ms / 209 ms / 27 ms; a build with nothing changed 100 ms / 41 ms / 9 ms. Cold build with an empty cache 1.7 s with cargo vs 2.0 s with Mitts (cargo first on 71 of 100); edit one file 364 ms / 596 ms / 315 ms (Mitts first on 49 of 71 against cargo). Totals for 12 parallel worktrees of every project: 76 min / 73 min / 13 min on macOS, 60 min / 52 min / 9 min on Linux x86_64 (Ryzen 9 9950X), 78 min / 76 min / 22 min on Linux aarch64. |
| **Workload** | 100 open-source Rust projects (90 on Linux x86_64), each built in 12 worktrees on 4 commits, plus second-worktree, branch-hop, no-op, single-file-edit, cold-cache and 10-commit-replay scenarios |
| **Metric** | wall-clock build time (median project and totals), rustc runs, disk written |
| **Hardware** | Apple M2 Ultra (APFS); AMD Ryzen 9 9950X (XFS); a Linux aarch64 machine (XFS) |
| **OS** | macOS; Linux x86_64; Linux aarch64 |
| **Toolchain** | Mitts 0.3.17, cargo, sccache 0.17.0 (rustc version not stated) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86-64, ARM64, RISC-V 64), macOS on Apple silicon, Windows x86-64 MSVC |
| **Install** | curl -fsSL https://mittsbuild.com/install.sh \| sh (or cargo install mitts) |
| **Links** | [repository](https://github.com/alex09x/mitts) · [documentation](https://mittsbuild.com) · [benchmark](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md) |

## Verdict

For repeat builds the numbers hold across 100 projects on three machines: 12 worktrees of the median project in 3.8 s vs 32 s with cargo and 31 s with sccache, and branch hops and no-op builds 11x to 23x faster than cargo. The README is upfront that cargo wins cold builds with an empty cache (71 of 100 projects) and is close on single-file edits.

**Why tier C:** First-party study with a published method and per-project results (mittsbuild.com/the-hundred), three named machines, medians of 3 repeats with parity checks; the rustc version is not given in the README.

## Use it when

- You keep many worktrees or switch branches often (including parallel AI-agent worktrees) and keep rebuilding the same dependencies
- Several projects on one machine share most of their dependency graph

## Skip it when

- You build once from a clean, empty cache (typical ephemeral CI without cache restore): cargo was faster on most projects
- Your edit-compile loop is inside one large crate, where cargo's incremental compilation won by up to 8.6 s on x86_64
- You need a remote or team cache, which Mitts doesn't have yet

## How it is fast

Mitts plans the workspace itself and calls rustc directly; every compile action is keyed by a hash of all its inputs and its output is stored once in a machine-wide immutable store, then restored into any worktree, branch or project that needs the same unit instead of being recompiled.

## What it costs

- A second build tool beside Cargo, with its own semantics for proc macros that read files (they must be declared)
- Hashing inputs and filling the store makes the first cold build slower

## Problems with the evidence

- First-party study; the tool is pre-release
- Ten projects are missing from the x86_64 run with no recorded cause
- Measured with Mitts 0.3.17; the current release is 0.5.x, and sharing workspace crates now needs MITTS_SHARE_WORKSPACE_CRATES=1
- Some units are never cached (cdylib, dylib, staticlib, untracked env! reads)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Measured with Mitts `0.3.17` across **100 open-source Rust projects** on macOS (Apple M2 Ultra, APFS) and Linux ARM64 (XFS), and **90** on Linux x86_64 (AMD Ryzen 9 9950X, XFS), against plain `cargo` and `cargo` with `sccache` (`0.17.0`). Every reading is the median of 3 repeats with diagnostic, exit-code and test-result parity checked; all measured projects stay in the totals (`0`, `7` and `0` ru…
>
> — [github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d426…](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md)

> Each row is the build time of the median project (every tool's own median over the projects, linear scale per row), with the number of projects on which Mitts finished first beside it. On macOS the median project builds its 12 worktrees in **32 s** with `cargo`, **31 s** with `cargo` + `sccache` and **3.8 s** with Mitts. With a warm local store, a second clean worktree takes **1.7 s**, **1.6 s** a…
>
> — [github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d426…](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md)

> - **Cold build, empty cache.** Plain `cargo` finishes first on 71 of 100 macOS projects (60 of 90 on Linux x86_64, 77 of 100 on Linux aarch64), by up to 6.2 s on the largest ones, because Mitts hashes inputs and fills an empty store. The median project takes **1.7 s** with `cargo` and **2.0 s** with Mitts. Mitts is ahead of a cold `sccache` (**2.4 s**, Mitts first on 86 of 100). - **Edit one file.…
>
> — [github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d426…](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md)

> Building **12 parallel worktrees** on 4 commits across all projects, totals per machine:  | Machine | Time: `cargo` / `sccache` / Mitts | `rustc` runs: `cargo` / Mitts | Disk written: `cargo` / Mitts | |---|---|---|---| | macOS, APFS, M2 Ultra (100 projects) | 76 min / 73 min / **13 min** | 90,961 / **6,905** | 641 GB / **112 GB** | | Linux x86_64, XFS, Ryzen 9 9950X (90 projects) | 60 min / 52 mi…
>
> — [github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d426…](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md)

> CPU time on macOS drops from **20.3 h** (`cargo`) and **8.0 h** (`sccache`) to **2.7 h**. The x86_64 machine measured 90 projects, not 100: ten projects are missing from that run (similar, smallvec, smol, syntect, tealdeer, tera, textwrap, tokei, tower-http, xh), and the cause is not recorded.
>
> — [github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d426…](https://github.com/alex09x/mitts/blob/a690e28bdfd1be06a101e9b2a408f56f2d4260ec/README.md)

</details>
