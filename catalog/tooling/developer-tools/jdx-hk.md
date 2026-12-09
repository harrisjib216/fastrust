# hk (Git hook and lint runner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Git hook and lint runner that runs linters concurrently with per-file locks; its pinned benchmark is 1.3x to 2.2x faster than pre-commit and 1.2x to 1.7x faster than lefthook.

| | |
|---|---|
| **Beats** | pre-commit 4.6.2 (Python), the usual Git hook framework; lefthook 2.1.15 (Go) and prek 0.5.4 (Rust) also measured |
| **Claimed result** | Generated repo of about 6,000 files, 8-CPU Intel Core Ultra 5 325, medians: check every file hk 3.22 s vs pre-commit 7.24 s, lefthook 5.04 s, prek 5.83 s; commit of about 60 files hk 1.37 s vs pre-commit 2.97 s, lefthook 1.81 s; small commit hk 1.04 s vs pre-commit 2.02 s, lefthook 1.27 s; fix every file hk 10.4 s vs pre-commit 13.4 s, prek 11.8 s, lefthook 17.9 s. The page states hk is 1.6× faster than lefthook when checking, 1.3× on the commit and 1.2× on the small commit; against pre-commit 2.2x, 2.2x, 1.9x and 1.3x (ratios derived from page data) |
| **Workload** | A generated repository of about 6,000 Python, JS/TS, JSON, shell, YAML, CSS and Markdown files; ten fixers (black, ruff format, ruff check, Prettier, ESLint, jq, yq, shfmt, trailing whitespace, final newline) plus mypy and tsc, run as fix-all, check-all, a ~60-file pre-commit hook and an 8-file pre-commit hook, each tool in its fastest safe configuration; 10 or 20 timed runs per scenario |
| **Metric** | wall time (median) |
| **Hardware** | jdx-perf-v1 runner: Intel Core Ultra 5 325, 8 CPUs, 15 GB RAM |
| **OS** | Ubuntu 24.04.4 LTS (kernel 6.8.0-146-generic), x86_64 |
| **Toolchain** | hk 2.6.0, lefthook 2.1.15, pre-commit 4.6.2, prek 0.5.4; Python 3.14.7, Node 26.10.0; timed with tak 0.0.13 |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | mise use hk, brew install hk, or cargo install hk --locked |
| **Links** | [repository](https://github.com/jdx/hk) · [documentation](https://hk.jdx.dev) · [benchmark](https://hk.jdx.dev/benchmarks) |

## Verdict

The published run (hk 2.6.0, 2026-10-13, CI runner with pinned tool versions) has hk fastest in every scenario, with every tool's output checked byte for byte: against pre-commit it was 2.2x faster checking a whole repository (3.22 s vs 7.24 s) and on a 60-file commit (1.37 s vs 2.97 s), 1.9x on a small commit and 1.3x fixing every file. The margins over lefthook (1.2x to 1.7x) and prek (level on fix-all) are small. The time is almost all in the linters (black, ruff, Prettier, ESLint, mypy, tsc); hk wins by scheduling them concurrently with file locks, not by doing less work.

**Why tier A:** First-party, but the harness (benchmark/ with tak.toml, generator and pinned mise.toml) is public, the results file records the machine, OS, kernel, seed and every tool and linter version, and each timed sample is checked for correct output.

## Use it when

- Pre-commit hooks with several independent linters and formatters, where running them concurrently saves the start-up time of each
- Whole-repository lint checks in CI where you want all checks to run at once

## Skip it when

- Projects relying on pre-commit's hook repository ecosystem and isolated per-hook environments, which hk does not replicate
- A single linter per hook: there is nothing to overlap, and the linter's own time dominates

## How it is fast

hk starts independent steps together and uses per-file read/write locks so two fixers never write the same file at once, then stages each step's files as it finishes. pre-commit runs hooks one after another (batching files across CPUs within a hook), and lefthook runs fixers in turn; on small commits, where tool start-up dominates, overlapping those start-ups is most of the gain.

## What it costs

- Configuration is written in Pkl rather than YAML
- Concurrent steps compete for CPU with other work on the machine

## Problems with the evidence

- First-party benchmark, measured with hk 2.6.0; hk is now at 2.16.0
- Nearly all the time is spent in the linters, so the gap depends on how many independent steps a configuration has
- pre-commit and prek leave fixes unstaged and fail the commit, so the user's retry is outside the measurement, as the page notes
- On fixing every file hk and prek are close (10.4 s vs 11.8 s median), and hk's run-to-run spread there is wide (9.92 s to 15.5 s)

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Measured 2026-10-13 on 8 CPUs (Intel(R) Core(TM) Ultra 5 325) , Ubuntu 24.04.4 LTS. hk 2.6.0, lefthook 2.1.15, pre-commit 4.6.2, prek 0.5.4.
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> Check every file Every file is already clean and nothing writes. hk is 1.6× faster than lefthook, the fastest other tool.
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk 3.22 s 3.19 s ± 85 ms 3.05 s–3.34 s 10 lefthook 5.04 s 5.08 s ± 172 ms 4.87 s–5.34 s 10 prek 5.83 s 6.33 s ± 1.94 s 4.53 s–9.71 s 10 pre-commit 7.24 s 7.80 s ± 1.99 s 5.86 s–11.3 s 10
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk is 1.3× faster than lefthook, the fastest other tool.
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk 1.37 s 1.41 s ± 109 ms 1.29 s–1.64 s 20 lefthook 1.81 s 1.81 s ± 21 ms 1.76 s–1.85 s 20 prek 2.16 s 2.16 s ± 24 ms 2.12 s–2.22 s 20 pre-commit 2.97 s 2.97 s ± 38 ms 2.92 s–3.09 s 20
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> Commit About 60 staged files with defects, fixed by each tool's pre-commit hook.
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk is 1.2× faster than lefthook, the fastest other tool.
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk 1.04 s 1.04 s ± 71 ms 950 ms–1.13 s 20 lefthook 1.27 s 1.26 s ± 11 ms 1.25 s–1.29 s 20 prek 1.27 s 1.28 s ± 11 ms 1.25 s–1.29 s 20 pre-commit 2.02 s 2.02 s ± 22 ms 2.00 s–2.07 s 20
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> hk 10.4 s 11.7 s ± 2.12 s 9.92 s–15.5 s 10 prek 11.8 s 11.8 s ± 52 ms 11.7 s–11.9 s 10 pre-commit 13.4 s 13.4 s ± 54 ms 13.4 s–13.5 s 10 lefthook 17.9 s 17.9 s ± 121 ms 17.7 s–18.1 s 10
>
> — [hk.jdx.dev/benchmarks](https://hk.jdx.dev/benchmarks)

> The generated repository contains about 6,000 files: 4,000 Python, 500 JavaScript and TypeScript, 500 JSON, 500 shell, 250 YAML, 200 CSS, and 200 Markdown.
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/doc…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/docs/benchmarks.md)

> The commit scenarios measure one hook invocation. hk and lefthook stage their fixes. pre-commit and prek leave fixes unstaged and return a failure, requiring the user to stage the changes and retry the commit. That manual work and retry are outside the measurement.
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/doc…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/docs/benchmarks.md)

> "runner": "jdx-perf-v1 (8 CPUs)",     "os": "Ubuntu 24.04.4 LTS",     "kernel": "6.8.0-146-generic",     "arch": "x86_64",     "cpu": "Intel(R) Core(TM) Ultra 5 325",     "cpus": 8,     "memory_gb": 15
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/ben…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/benchmark/results.json)

> "hk": "2.6.0",     "lefthook": "2.1.15",     "pre-commit": "4.6.2",     "prek": "0.5.4",     "tak": "0.0.13"
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/ben…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/benchmark/results.json)

> "files": 6159
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/ben…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/benchmark/results.json)

> "python": "3.14.7"
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/ben…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/benchmark/results.json)

> "node": "26.10.0"
>
> — [github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/ben…](https://github.com/jdx/hk/blob/f40a32bc518e7624dd59a5d9bb0ecdc6ea6d94a7/benchmark/results.json)

</details>
