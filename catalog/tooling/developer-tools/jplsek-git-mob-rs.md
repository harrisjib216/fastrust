# git_mob_rs (native git-mob co-author helper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Native rewrite of the Node.js git-mob co-author tool whose commands finish in about 4 ms instead of 80-90 ms.

| | |
|---|---|
| **Beats** | git-mob, the Node.js co-author helper from findmypast-oss (git-solo and git-mob commands) |
| **Claimed result** | git-solo: 4.3 ms vs 80.4 ms (18.52 ± 5.22 times faster); git-mob ts: 4.4 ms vs 88.5 ms (20.17 ± 5.59 times faster); README summary "Over 15x faster". |
| **Workload** | Setting the git commit template for solo work (git-solo) and for one co-author (git-mob ts), hyperfine with 3 warm-up runs |
| **Metric** | wall-clock time per invocation (hyperfine mean) |
| **Measured** | 2021-05 |
| **Last commit** | 2024-10-26 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install git_mob_rs |
| **Links** | [repository](https://github.com/jplsek/git-mob-rs) · [benchmark](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md) |

## Verdict

The README's hyperfine runs show the native binaries finishing git-solo in 4.3 ms against 80.4 ms and git-mob in 4.4 ms against 88.5 ms, about 18x to 20x. The gap is almost entirely Node.js start-up for a command that only rewrites a commit template, so it holds for any such call, but the numbers date from May 2021 on an unstated machine and Node and git-mob versions.

**Why tier C:** First-party hyperfine output with the commands shown; no hardware, OS or tool versions stated.

## Use it when

- You switch co-authors often from the command line or from git hooks and notice the Node start-up delay

## Skip it when

- You rely on git-mob's editor plugins or features this port leaves out

## How it is fast

A small native binary that reads the co-author JSON and writes the commit template directly, so each call skips starting a Node.js runtime and loading its modules.

## What it costs

- Not a one-to-one port; configuration lives in the XDG config directory by default

## Problems with the evidence

- Numbers are from May 2021 with unstated hardware and Node.js and git-mob versions
- The saving is a fixed ~80 ms per command, which matters only for interactive or hook use

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> IMO, it shouldn't take ~50-120ms to set a template, so I wanted it to be faster by using a native implementation.
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> Summary: **Over 15x faster**
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> Benchmark #1: git-solo Time (mean ± σ):      80.4 ms ±  22.6 ms    [User: 84.4 ms, System: 7.7 ms]
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> Benchmark #2: target/release/git-solo Time (mean ± σ):       4.3 ms ±   0.1 ms    [User: 4.4 ms, System: 0.7 ms]
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> 18.52 ± 5.22 times faster than 'git-solo'
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> Benchmark #1: git-mob ts Time (mean ± σ):      88.5 ms ±  24.4 ms    [User: 93.0 ms, System: 8.8 ms]
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> Benchmark #2: target/release/git-mob ts Time (mean ± σ):       4.4 ms ±   0.1 ms    [User: 4.4 ms, System: 0.7 ms]
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

> 20.17 ± 5.59 times faster than 'git-mob ts'
>
> — [github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf66…](https://github.com/jplsek/git-mob-rs/blob/286eeb6f23c629402e9216901241daf665189875/README.md)

</details>
