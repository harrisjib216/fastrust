# hl (JSON and logfmt log viewer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Parallel JSON/logfmt log viewer; in the README's run it formatted a 2.3 GiB log in about 1 s, against 34 s for fblog and over 2 minutes for humanlog.

| | |
|---|---|
| **Beats** | humanlog v0.8.9 (Go), the common JSON-log prettifier; hlogf v1.4.1 and fblog v4.17.0 also measured |
| **Claimed result** | 2.3 GiB, 6 000 000-line log to /dev/null on an Apple M1 Max: hl v0.35.2 1.060 s (~1.1 seconds, 922% cpu); hlogf v1.4.1 8.787 s; fblog v4.17.0 34.327 s; humanlog v0.8.9 2:03.25 (~123 seconds). About 116x faster than humanlog, 32x faster than fblog and 8.3x faster than hlogf in wall time; hl used 9.33 s user CPU against hlogf's 6.79 s and humanlog's 136.18 s (ratios derived from page data) |
| **Workload** | Render a 2.3 GiB, 6,000,000-line JSON log file in color with each tool's default formatting and discard the output (> /dev/null); one shell time run per tool |
| **Metric** | wall time (shell time) |
| **Hardware** | MacBook Pro (16-inch, 2021), Apple M1 Max |
| **OS** | macOS Tahoe 26.2 |
| **Toolchain** | hl v0.35.2, hlogf v1.4.1, humanlog v0.8.9, fblog v4.17.0 (release binaries assumed) |
| **Measured** | 2026-01-17 |
| **Last commit** | 2026-10-22 |
| **Platforms** | Linux, macOS and Windows binaries; Homebrew, Scoop, Arch Linux extra, cargo install |
| **Install** | brew install hl (or cargo install --locked --git https://github.com/pamburus/hl.git, or a release binary) |
| **Links** | [repository](https://github.com/pamburus/hl) · [documentation](https://github.com/pamburus/hl/blob/master/README.md) · [benchmark](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md#performance) |

## Verdict

The README's timed runs match its summary: hl v0.35.2 formatted a 2.3 GiB, 6,000,000-line log in 1.060 s against 2:03.25 for humanlog v0.8.9, 34.327 s for fblog and 8.787 s for hlogf. Most of the wall-time lead over hlogf comes from parallelism: hl ran at 922% CPU and spent 9.33 s of user time, more than hlogf's 6.79 s on one core. Against humanlog it also used far less CPU (136.18 s user). One run each on one laptop, with a log file that is not published.

**Why tier C:** First-party. The README gives the machine, OS, every tool's version and the exact time commands, but the 2.3 GiB log and the reproduction notes (issue #132) are not in the repository.

## Use it when

- Reading or filtering large JSON or logfmt log files (hundreds of MB and up) on a multi-core machine
- You want level and time-range filtering and chronological sorting across several files without a log platform

## Skip it when

- Small or slowly streaming logs (kubectl logs -f, tail -f), where any of these tools keeps up and wall time is dominated by the producer
- CPU-constrained hosts: hl used more total CPU time than hlogf in the same run

## How it is fast

hl splits the input into blocks and parses and formats them on all cores (922% CPU in the README run), while hlogf, fblog and humanlog process the stream on one thread. It also indexes files so later filtering by time or level can skip blocks without re-parsing.

## What it costs

- Different output format and query syntax from humanlog, so scripts and habits do not carry over
- Uses every core by default while formatting a big file

## Problems with the evidence

- One timed run per tool on one laptop; the 2.3 GiB log file is not published and the reproduction notes live in an issue that is not in the repository
- hl ran on about ten cores and the others on one; the lead over hlogf is parallelism, not less work per line (9.33 s vs 6.79 s user CPU)
- The flags differ by tool (hl -c, hlogf and humanlog --color always, fblog defaults), so the formatting work is similar but not identical
- Measured with hl v0.35.2; the repository is now at 0.36.5

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> * MacBook Pro (16-inch, 2021)   * __CPU__:   Apple M1 Max CPU   * __OS__:    macOS Tahoe 26.2   * __Data__:  ~ __2.3 GiB__ log file, __6 000 000__ lines
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> [hl](https://github.com/pamburus/hl) __v0.35.2__ ~ *1.1 seconds*
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> hl --config - example.log -c -o /dev/null  9.33s user 0.45s system 922% cpu 1.060 total
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> [hlogf](https://github.com/ssgreg/hlogf) __v1.4.1__ ~ *8.8 seconds*
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> hlogf example.log --color always > /dev/null  6.79s user 2.05s system 100% cpu 8.787 total
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> [humanlog](https://github.com/humanlogio/humanlog) __v0.8.9__ ~ *123 seconds*
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> humanlog --color always < example.log > /dev/null  136.18s user 7.17s system 116% cpu 2:03.25 total
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> [fblog](https://github.com/brocode/fblog) __v4.17.0__ ~ *34 seconds*
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> fblog example.log > /dev/null  31.92s user 2.39s system 99% cpu 34.327 total
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

> See [#132](https://github.com/pamburus/hl/issues/132) for how to repeat measurements
>
> — [github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88…](https://github.com/pamburus/hl/blob/3aae7bc70c6519110cd579ac70479fbc2989c88b/README.md)

</details>
