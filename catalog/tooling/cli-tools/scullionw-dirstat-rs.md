# dirstat-rs (ds)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Parallel disk usage CLI that claims to be 2x faster than du and 4x faster than ncdu, dua and dust.

| | |
|---|---|
| **Beats** | du (coreutils), ncdu, dutree, dua, du-dust and WinDirStat |
| **Claimed result** | 2X faster than du; 4X faster than ncdu, dutree, dua and du-dust; 6X faster than windirstat (4-core hyperthreaded CPU) |
| **Workload** | Disk usage summary of a directory tree (not described) |
| **Metric** | time |
| **Hardware** | 4-core hyperthreaded CPU (model not stated) |
| **Measured** | 2019-01 |
| **Last commit** | 2026-05-05 |
| **Platforms** | Windows, macOS and Linux |
| **Install** | cargo install dirstat-rs (or brew install scullionw/tap/dirstat-rs) |
| **Links** | [repository](https://github.com/scullionw/dirstat-rs) · [documentation](https://docs.rs/crate/dirstat-rs) · [benchmark](https://github.com/scullionw/dirstat-rs/blob/41d46b7bd3475b1bdce78328e11c7acdffe73952/README.md) |

## Verdict

The README states 2X faster than du, 4X faster than ncdu, dutree, dua and du-dust, and 6X faster than WinDirStat on a 4-core hyperthreaded CPU, with no timings, directory, OS or commands. The figures date from January 2019, before dua and dust adopted parallel walkers of their own, so the comparison with them is likely out of date.

**Why tier D:** Bare speedup claims in the README; no published measurements or benchmark script.

## Use it when

- You want a quick parallel size tree on Windows or a many-core machine

## Skip it when

- You already use dua or dust, which walk in parallel too

## How it is fast

It walks directories in parallel with rayon and on Windows reads on-disk sizes with GetCompressedFileSizeW; du and ncdu walk one directory at a time.

## What it costs

- Fewer options than du (no exclude patterns or inode counts)

## Problems with the evidence

- No timings, commands or test tree published
- Claims date from 2019 and predate parallel walkers in dua and dust

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-09</summary>

> 2X faster than du  4X faster than ncdu, dutree, dua, du-dust  6X faster than windirstat  (On 4-core hyperthreaded cpu)
>
> — [github.com/scullionw/dirstat-rs/blob/41d46b7bd3475b1bdce78328e11c7a…](https://github.com/scullionw/dirstat-rs/blob/41d46b7bd3475b1bdce78328e11c7acdffe73952/README.md)

</details>
