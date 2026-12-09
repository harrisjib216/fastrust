# Blaze (incremental Rust compiler and build daemon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Independent Rust front end and code generator run as a daemon, which rebuilds after small edits 4-26x faster than cargo but builds cold no faster.

| | |
|---|---|
| **Beats** | cargo build (rustc 1.99.0, dev profile, incremental on, rust-lld) |
| **Claimed result** | Median of 5, seconds, cargo vs blaze: ripgrep edit in a library 0.79 vs 0.08 (10.2x), edit in main 0.57 vs 0.10 (5.6x); just edit in a library 0.92 vs 0.07 (14.1x); nushell edit in a library 6.19 vs 0.24 (26.2x), edit in main 1.55 vs 0.42 (3.7x); cold builds ripgrep 6.16 vs 6.96 (0.9x) and nushell 35.51 vs 37.19 (1.0x); daemon ready after a cold nushell build 75.93 s |
| **Workload** | harness/realbench.py: blaze build against cargo build on ripgrep 15.1.0, just 1.43.0 and nushell 0.108.0 at pinned tags; cold builds with an empty and a warm store, a no-op build, and three kinds of one-line edit, with program output compared after each edit. |
| **Metric** | build time (wall clock) |
| **Hardware** | AWS c6i.16xlarge, Intel Xeon Platinum 8375C at 2.90 GHz, 64 vCPU, 123 GB |
| **OS** | NixOS, Linux 6.18.53 |
| **Toolchain** | rustc 1.99.0 (b940084d7 2026-09-28), dev profile, incremental on, no RUSTFLAGS; rust-lld on both sides; Blaze Cranelift backend |
| **Measured** | 2026-10-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS arm64, Linux arm64 and x86-64; Windows experimental |
| **Install** | curl -fsSL https://ix.dev/blaze \| sh |
| **Links** | [repository](https://github.com/indexable-inc/blaze) · [documentation](https://ix.dev/blaze) · [benchmark](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md) |

## Verdict

On the first real-project run, after a one-line edit Blaze's daemon rebuilt in 0.08 s against cargo's 0.79 s on ripgrep and in 0.24 s against 6.19 s on nushell (10.2x to 26.2x for library edits; 3.7x to 5.7x for edits in main). Cold builds are cargo's own and take 0.9x to 1.0x as long, and the daemon then needs about twice cargo's build time before edits are fast. The README's "19x to 83x" scoreboard is an image, and the project calls its earlier scoreboard stale.

**Why tier A:** First-party, but the harness, pinned projects, machine, rustc version and linker are all stated, with median and range of 5 runs.

## Use it when

- Edit-compile-run loops on large workspaces where cargo's incremental rebuild takes seconds

## Skip it when

- Release builds and CI: the first build is cargo's own
- You can't accept a second compiler front end whose language coverage lags rustc's (the project tracks known differences)

## How it is fast

A daemon keeps the workspace loaded and compiles per item rather than per crate, from a content-addressed store keyed per function, so an edit recompiles only the functions it changes. Code runs through a lazy JIT with profile-guided recompilation and no link step.

## What it costs

- A long-running daemon and an extra on-disk store
- A clean-slate front end and borrow checker that can differ from rustc's

## Problems with the evidence

- Single machine, first run of the harness; the project says a newer run exists in a file not yet published
- Cold builds are no faster, and the daemon then spends about 2x cargo's build time getting ready
- Only dev-profile builds with Cranelift compared
- The README's 19x to 83x headline is an SVG image

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | ripgrep 15.1.0 | cold, empty store: command returns | 6.16 (6.13-6.21) | 6.96 (6.90-7.07) | 0.9x | cargo (wrapper) |
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> | | edit: body of `main` | 0.57 (0.51-0.69) | 0.10 (0.10-1.23) | 5.6x | daemon; output same 5/5 | | | edit: body in a library | 0.79 (0.77-1.07) | 0.08 (0.07-0.09) | 10.2x | daemon; output same 5/5 |
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> | | edit: body in a library | 0.92 (0.84-1.01) | 0.07 (0.06-0.07) | 14.1x | daemon; output same 5/5 |
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> | nushell 0.108.0 | cold, empty store: command returns | 35.51 (35.41-35.68) | 37.19 (36.91-37.46) | 1.0x | cargo (wrapper) | | | cold, empty store: daemon ready | | 75.93 (75.55-79.91) | 0.5x | |
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> | | edit: body of `main` | 1.55 (1.51-1.68) | 0.42 (0.41-10.41) | 3.7x | daemon; output same 5/5 | | | edit: body in a library | 6.19 (6.10-7.46) | 0.24 (0.23-0.38) | 26.2x | daemon; output same 5/5 |
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> Machine: dev-aws-6, AWS c6i.16xlarge, Intel Xeon Platinum 8375C at 2.90 GHz, 64 vCPU, 123 GB, NixOS, Linux 6.18.53
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> Toolchain: rustc 1.99.0 (b940084d7 2026-09-28), dev profile, incremental on, no `RUSTFLAGS`.
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> release build. Measured on 2026-10-20.
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/docs/results.md)

> <img alt="19x to 83x faster rebuilds than cargo"
>
> — [github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e32…](https://github.com/indexable-inc/blaze/blob/98fe80b1e756b4175c5bed4f4f19e3268e335755/README.md)

</details>
