# prek (Git hook manager compatible with pre-commit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of pre-commit that reads the same config; 1.3-1.8x faster on generic hooks, up to 24x when its built-in Rust hooks and concurrency apply.

| | |
|---|---|
| **Beats** | pre-commit 4.6.1 (Python), the standard Git hook framework, running the same .pre-commit-config.yaml |
| **Claimed result** | Ten no-op hooks: prek saves 234 ms, gap narrows from 3.40x (one hook) to 1.78x (ten). 13 pre-commit-hooks checks, fast path off: pre-commit 1,942 ms vs prek 1,534 ms. Fast path on: 105 ms (14.59x vs 1,534 ms). Plus priority: 94 ms (16.37x). Plus two concurrent projects: 80 ms, 19.19x vs the no-fast-path run and 24.29x vs pre-commit. Without the fast path prek is about 1.27x faster than pre-commit (derived from page data) |
| **Workload** | A repository of 960 workload files, clean worktree, warm hook environments and file caches: 1 or 10 local hooks running `true`, then 13 hooks from pre-commit-hooks v6.0.0 run with optimizations added one at a time; installation and network time excluded |
| **Metric** | wall time (pooled median of 30 runs) |
| **Hardware** | Apple M3 Pro, 12 cores, 18 GiB RAM |
| **OS** | macOS 27.0 |
| **Toolchain** | prek 0.5.5 PyPI binary wheel; pre-commit 4.6.1 on Python 3.14.6; hyperfine 1.20.0; Git 2.54.0 |
| **Measured** | 2026-10-05 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Prebuilt binaries for macOS, Linux and Windows |
| **Install** | uv tool install prek, pip install prek, brew install prek, or cargo install --locked prek |
| **Links** | [repository](https://github.com/j178/prek) · [documentation](https://prek.j178.dev/) · [benchmark](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md) |

## Verdict

How much faster depends on whether prek can replace the hooks. With ten no-op hooks the framework itself was 1.78x faster than pre-commit (3.40x with one hook); running the 13 pre-commit-hooks checks as their original Python implementations it took 1,534 ms against 1,942 ms, about 1.27x. The headline 24.29x comes only after prek swaps those hooks for its built-in Rust versions and adds priority groups and a two-project split, and the docs themselves say a slow hook such as cargo clippy leaves about 1.05x.

**Why tier A:** First-party, but the scripts are public at a pinned commit and the page states the machine, OS, every tool version, and the sampling (5 warmups, 30 hyperfine runs, pooled median).

## Use it when

- Your hooks are mostly quick checks from pre-commit-hooks, which prek runs natively
- Commits feel slow because the framework, not the hooks, dominates: many hooks, a large repository where git diff is expensive
- You can mark independent hooks with priorities or split a monorepo into projects

## Skip it when

- One slow hook (a type checker, cargo clippy) dominates the run, so framework savings are small
- You rely on pre-commit behaviour prek does not reproduce exactly; check its compatibility notes first

## How it is fast

A native binary starts faster than Python and does less work per hook. For hooks it recognizes from pre-commit-hooks it runs built-in Rust implementations that report whether they changed files, so it can skip the git diff that pre-commit runs before and after every hook (14 diffs for 13 hooks). Hooks with the same priority and sibling projects in a monorepo run concurrently, and Python environments are built with uv.

## What it costs

- The fast path runs prek's own reimplementations rather than the pinned hook code; it can be disabled with PREK_NO_FAST_PATH=1
- Priority groups need care: hooks that modify the same files must not share one

## Problems with the evidence

- Forward and reverse run orders differed by up to 14%, which the page says is close to the smaller scheduling gains
- The 24.29x stacks three prek-only features on top of the fast path; the like-for-like run of the same Python hooks was 1.27x
- One machine (macOS on Apple silicon); git diff cost, and so the gap, varies with repository size
- Measured with prek 0.5.5; the repository is at 0.6.x
- An independent run by Hugo van Kemenade (2025) across 84 real repositories found prek 2.16x faster than pre-commit on run --all-files and 4.50x on install-hooks

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> prek saves 234 ms in absolute time, while the relative gap narrows from 3.40x to 1.78x.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> Now we replace `true` with 13 unique hooks from [`pre-commit-hooks`](https://github.com/pre-commit/pre-commit-hooks).
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> The `pre-commit` reference takes 1,942 ms. prek completes the same workload in 1,534 ms, 21% less time.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> The median falls from 1,534 ms to 105 ms: 93% less time, or a 14.59x speedup.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> With the fast path retained, priority scheduling lowers the median from 105 ms to 94 ms, another 11% reduction. That is 16.37x faster than the no-fast-path baseline.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> Across the complete ladder, prek falls from 1,534 ms to 80 ms: 94.8% less time, or a 19.19x speedup. The final configuration is 24.29x faster than the `pre-commit` reference.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> If `cargo clippy` takes 30 seconds, even cutting everything around it from roughly 1.5 seconds to 0.1 seconds only changes the total from 31.5 seconds to 30.1 seconds: about a 1.05x speedup.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> - Date: 2026-10-05 - OS: macOS 27.0 - CPU: Apple M3 Pro, 12 cores - RAM: 18 GiB - prek: `0.5.5` (PyPI binary wheel) - pre-commit: `4.6.1` - Python: `3.14.6`
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> - Variation: forward and reverse medians differed by up to 14%, relative to the   faster order; treat these timings and ratios as approximate.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> In the versions measured here, `pre-commit` captures one diff before running the hooks and another after every hook that executes. Thirteen executed hooks can therefore require 14 diffs.
>
> — [github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/…](https://github.com/j178/prek/blob/1832213e1560131685110d2294c112390a6f2a72/docs/benchmark.md)

> run --all-files 17m13s 7m59s 2.16 install-hooks 10m48s 2m24s 4.50 hyperfine 39.841s 5.539s 7.19
>
> — [hugovk.dev/blog/2025/ready-prek-go/](https://hugovk.dev/blog/2025/ready-prek-go/)

> I then ran each tool with run --all-files in serial on the 126 repos I have cloned right now, 84 of which have a .pre-commit-config.yaml file.
>
> — [hugovk.dev/blog/2025/ready-prek-go/](https://hugovk.dev/blog/2025/ready-prek-go/)

</details>
