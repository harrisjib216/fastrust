# fls (libc-less ls)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟡 stale

> A #![no_std], libc-free ls for Linux that beats GNU ls by 1.3x on recursive listings and by 2x to 5x on small directories.

| | |
|---|---|
| **Beats** | GNU ls (coreutils), with eza and lsd also measured |
| **Claimed result** | --color=never -R / : fls 0.31 s vs GNU ls 0.40 s, eza 3.3 s, lsd 7.5 s; --color=always -R / : 1.9 s vs 3.0 s, 6.7 s, 10 s; --color=auto ~ : 0.68 ms vs 1.6 ms, 1.8 ms, 4.4 ms; --color=auto -l ~ : 0.8 ms vs 4.3 ms, 5.3 ms, 5.1 ms. That is 1.29x, 1.58x, 2.35x and 5.4x faster than GNU ls (derived from page data). |
| **Workload** | Recursive listing of / to /dev/null or the terminal, and listing the home directory with and without -l |
| **Metric** | wall time (perf stat -r100) |
| **Hardware** | AWS instance (type not stated) |
| **OS** | Ubuntu 22.04 |
| **Toolchain** | nightly (rust-toolchain.toml) |
| **Measured** | 2023-10 |
| **Last commit** | 2025-04-14 |
| **Platforms** | Linux only; builds with a nightly toolchain |
| **Install** | cargo install --git https://github.com/saethlin/fls (the crates.io release is 0.1.0 from 2021) |
| **Links** | [repository](https://github.com/saethlin/fls) · [benchmark](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md) |

## Verdict

perf stat -r100 on an Ubuntu 22.04 AWS instance puts fls ahead of GNU ls in every column: 0.31 s vs 0.40 s for a recursive listing of / (about 1.3x), 1.9 s vs 3.0 s with colours forced, and 0.68 ms vs 1.6 ms and 0.8 ms vs 4.3 ms on a home directory. The large ratios are on millisecond workloads, where the README itself credits glibc start-up; the recursive whole-filesystem gain is a more modest 1.3x to 1.6x.

**Why tier C:** First-party perf stat runs with the commands as column headers; the instance type, filesystem and tool versions are not given.

## Use it when

- Interactive ls on Linux where you want GNU-compatible output that scripts can still parse
- Huge directories on slow network or HPC filesystems where avoiding stat matters

## Skip it when

- macOS or other non-Linux systems
- You need --color=auto colours that reflect permissions or symlink targets, which fls only sets from information getdents64 returns

## How it is fast

Calls getdents64 directly and uses the d_type it returns to skip most stat calls; links nothing, so there is no glibc start-up; under --color=auto it colours only from file name and d_type rather than stat-ing every entry.

## What it costs

- Nearly, not fully, POSIX-compliant
- --color=auto output differs from GNU ls because fls avoids stat calls

## Problems with the evidence

- Single unnamed AWS instance; filesystem and GNU ls, eza and lsd versions not stated
- Millisecond-scale results are dominated by process start-up rather than listing work
- The crates.io release is from 2021; current code installs from git and needs nightly

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> ## Wall time benchmarks, run on an Ubuntu 22.04 AWS instance with `perf stat -r100`
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> | `fls`    | 0.31 s                         | 1.9 s               | 0.68 ms        | 0.8 ms            |
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> | GNU `ls` | 0.40 s                         | 3.0 s               | 1.6 ms         | 4.3 ms            |
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> | `eza`    | 3.3 s                          | 6.7 s               | 1.8 ms         | 5.3 ms            |
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> | `lsd`    | 7.5 s                          | 10 s                | 4.4 ms         | 5.1 ms            |
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> Note that `fls` will crush GNU `ls` on tiny workloads for the same reason that an `x86_64-unknown-linux-musl` hello world program is faster than an `x86_64-unknown-linux-gnu` hello world: glibc is dynamically linked and unconditionally runs a lot of global initialization code before `main`.
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

> We directly call `getdents64` and parse the output, instead of juggling calls to `read_dir`.
>
> — [github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0…](https://github.com/saethlin/fls/blob/5bd969463fb9140094f5a1a4f1915b49a77dc0a2/README.md)

</details>
