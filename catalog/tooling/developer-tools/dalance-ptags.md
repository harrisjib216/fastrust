# ptags (parallel ctags wrapper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A wrapper that runs universal-ctags in parallel over git-tracked files; 3.15x to 5.90x faster than ctags -R on four large repositories with 16 threads.

| | |
|---|---|
| **Beats** | universal-ctags run once over the tree (ctags -R) |
| **Claimed result** | Seconds, ctags -R vs ptags -t 16: neovim 0.41s vs 0.13s (x3.15); LLVM 3.42s vs 0.58s (x5.90); Linux 23.64s vs 4.24s (x5.58); Chromium 32.23 vs 7.27s (x4.43). README: up to x5 faster than universal-ctags |
| **Workload** | Building a tags file for four git checkouts (neovim f5b0f5e17, 2,370 files, 0.1 GB; llvm ddf9edb4020, 29,670 files, 1.2 GB; linux 071e31e254e0, 52,998 files, 2.2 GB; chromium d79c68510b7e, 293,205 files, 13 GB) with `ctags -R` and with `ptags -t 16`. |
| **Metric** | time |
| **Hardware** | AMD Ryzen Threadripper 1950X (16 cores), 128 GB RAM |
| **OS** | CentOS 7.4.1708 |
| **Toolchain** | ptags 0.1.4 against Universal Ctags 0.0.0(f9e6e3c1); rustc not stated |
| **Measured** | 2018 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS, Windows (needs universal-ctags and git installed) |
| **Install** | cargo install ptags, or release binaries / AUR |
| **Links** | [repository](https://github.com/dalance/ptags) · [documentation](https://docs.rs/ptags) · [benchmark](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md) |

## Verdict

With 16 threads on a 16-core Threadripper, ptags 0.1.4 generated tags 3.15x to 5.90x faster than a single `ctags -R` on neovim, LLVM, Linux and Chromium checkouts, which matches 'up to x5' (and exceeds it once). The gain comes from running several ctags processes at once, so it scales with cores rather than doing less work per file, and the table is from 2018.

**Why tier C:** First-party, but the CPU, memory, OS, repositories with exact revisions, ctags build and thread count are all stated; there is no rustc version or published timing script.

## Use it when

- Regenerating tags for large git repositories on a many-core machine
- You want .gitignore'd build outputs and vendored junk excluded from tags automatically

## Skip it when

- Small repositories, where ctags -R already takes well under a second
- Directories that aren't git repositories, or when you need untracked files tagged
- Single- or dual-core machines, where there is little parallelism to exploit

## How it is fast

It asks git for the tracked file list (so ignored files are skipped), splits it into chunks and runs one ctags process per chunk on a thread pool, then merges and sorts the outputs into a single tags file; parsing itself is still ctags.

## What it costs

- Uses all requested cores and spawns many ctags processes
- Depends on external ctags and git binaries

## Problems with the evidence

- Measured with ptags 0.1.4 in 2018; ptags is now 0.3.5 and universal-ctags has moved on
- ctags -R walks every file while ptags only tags git-tracked files, so the two may not process the same set
- The speedup comes from 16 parallel ctags processes on 16 cores; per-core work is not reduced
- The Chromium ctags time is printed without a unit (32.23)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> - Call `ctags` command in parallel for acceleration     - Up to x5 faster than universal-ctags
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md)

> - CPU: Ryzen Threadripper 1950X - MEM: 128GB - OS : CentOS 7.4.1708
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md)

> | source0 | https://github.com/neovim/neovim | f5b0f5e17 | 2370 | 0.1 | | source1 | https://github.com/llvm-mirror/llvm | ddf9edb4020 | 29670 | 1.2 | | source2 | https://github.com/torvalds/linux | 071e31e254e0 | 52998 | 2.2 | | source3 | https://github.com/chromium/chromium | d79c68510b7e | 293205 | 13 |
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md)

> | `ctags -R` | Universal Ctags 0.0.0(f9e6e3c1) | 0.41s ( x1 ) | 3.42s ( x1 ) | 23.64s ( x1 ) | 32.23 ( x1 ) | | `ptags -t 16` | ptags 0.1.4 | 0.13s ( x3.15 ) | 0.58s ( x5.90 ) | 4.24s ( x5.58 ) | 7.27s ( x4.43 ) |
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md)

> - Search git tracked files only ( `.gitignore` support )
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/README.md)

> version = "0.3.5"
>
> — [github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19…](https://github.com/dalance/ptags/blob/7a2ac8e27670ebfb9d28c6114c8e409526c19895/Cargo.toml)

</details>
