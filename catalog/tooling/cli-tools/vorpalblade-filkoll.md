# filkoll (pacman file-owner lookup and command-not-found handler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Command-not-found and file-owner lookup for Arch Linux that answers from a prebuilt memory-mapped index; about 46x faster than pkgfile on one lookup (5.2 ms vs 239 ms).

| | |
|---|---|
| **Beats** | pkgfile, Arch Linux's tool for finding which package provides a file (an unreleased build with improvements, as used by the author) |
| **Claimed result** | hyperfine --warmup 5 -N, 'binary uv' lookup: filkoll 5.2 ms ± 1.6 ms vs pkgfile -b 239.0 ms ± 25.6 ms (user CPU 3.3 ms vs 1310.1 ms): '46.32 ± 15.48 times faster'. |
| **Workload** | Looking up which Arch package provides the command 'uv' (exact and fuzzy match), as a command-not-found handler does |
| **Metric** | wall time (ms, hyperfine mean) |
| **OS** | Arch Linux |
| **Last commit** | 2026-09-01 |
| **Platforms** | Arch Linux only |
| **Install** | AUR package filkoll (the only supported install), then enable filkoll-update.timer |
| **Links** | [repository](https://github.com/VorpalBlade/filkoll) · [documentation](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md) · [benchmark](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md) |

## Verdict

A single hyperfine run looking up the binary 'uv' took 5.2 ms with filkoll and 239.0 ms with pkgfile, 46.32 ± 15.48 times faster; pkgfile spent 1310.1 ms of user CPU against 3.3 ms, so the gap reflects the different lookup strategy, not noise.

**Why tier C:** First-party; the exact hyperfine command and output are shown, but one query only, with no hardware, OS details or toolchain stated.

## Use it when

- You want an Arch command-not-found handler that does not add a noticeable pause when you mistype a command
- You look up which package owns a binary often, with fuzzy matching

## Skip it when

- You are not on Arch Linux, or need pkgfile's general file and regex searches
- You cannot run the nightly index update job

## How it is fast

A timer job turns pacman's .files databases into an rkyv archive of binaries and their packages with interned strings; a lookup memory-maps that file and reads the archived records in place (zero-copy). pkgfile scans its per-repository file lists on each query, in parallel: 1310.1 ms of user CPU for 239.0 ms of wall time in this run.

## What it costs

- The index must be rebuilt (filkoll-update.timer) after repository syncs, so results can lag the package databases
- Narrower than pkgfile: built for binary lookups rather than arbitrary file searches

## Problems with the evidence

- One lookup (uv) on one unstated machine; the spread is wide (± 15.48 on the ratio)
- The pkgfile build was an unreleased version, so a packaged pkgfile may differ
- No hardware, kernel or rustc version given; date of the measurement not stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> filkoll is much faster than pkgfile (and this is using an unreleased version of pkgfile that has some improvements).
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md)

> hyperfine --warmup 5 -N "filkoll/target/release/filkoll binary uv" "pkgfile/build/pkgfile -b uv"
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md)

> Time (mean ± σ):       5.2 ms ±   1.6 ms    [User: 3.3 ms, System: 1.5 ms]
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md)

> Time (mean ± σ):     239.0 ms ±  25.6 ms    [User: 1310.1 ms, System: 54.7 ms]
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md)

> 46.32 ± 15.48 times faster than pkgfile/build/pkgfile -b uv
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/README.md)

> use memmap2::Mmap;
>
> — [github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d…](https://github.com/VorpalBlade/filkoll/blob/19eb18110e077c75aa00dd69bb8c52d51af6dabe/crates/filkoll/src/lookup.rs)

</details>
