# rmx (rm replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> GNU-rm-compatible remover with trash and shred options whose "4x faster than rm" benchmark mostly times process launches against already-deleted paths.

| | |
|---|---|
| **Beats** | GNU rm -rf (also the rmt and rmd Rust tools) |
| **Claimed result** | Criterion times, rmx vs rm vs rmt vs rmd: files 4.9297ms vs 19.991ms vs 10.003ms vs 9.2056ms; recursively nested folders 4.9784ms vs 20.122ms vs 10.135ms vs 9.3328ms; multiple deeply nested folders 4.8809ms vs 19.504ms vs 10.308ms vs 9.2406ms. rmx vs rm is about 4.0x on each row (derived from page data) |
| **Workload** | rm -rf of 500 empty files, a chain of 100 nested directories, and 20 such chains, each fixture created once per Criterion group |
| **Metric** | time per invocation (Criterion) |
| **Hardware** | Alienware M15 R6 |
| **Toolchain** | cargo bench (Criterion), rmx built with escargot in release mode |
| **Measured** | 2022-10 |
| **Last commit** | 2022-10-21 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install rmx |
| **Links** | [repository](https://github.com/demfabris/rmx) · [documentation](https://docs.rs/rmx) · [benchmark](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md) |

## Verdict

The benchmark does not measure deletion. Each Criterion group builds its directory once, outside b.iter, so only the first of many iterations removes anything and the rest run rm/rmx against a path that no longer exists; and because the stored Command gets .arg("-r").arg("-f").arg(path) appended on every iteration, the argument list grows throughout the run. The 4x figures therefore reflect process start-up and argument handling, not removal speed. The project has had no commits since October 2022.

**Why tier C:** First-party; the Criterion code is public and the machine is named (Alienware M15 R6), but no OS, rm version or rustc version, and the harness is flawed as described.

## Use it when

- You want rm-compatible flags plus system trash integration (-t) or shredding on several platforms

## Skip it when

- You need faster deletion of large trees; there is no valid evidence it beats rm
- You need a maintained tool

## How it is fast

Not demonstrated; the author describes it as a close port of GNU rm with improved performance for large files and deep directories.

## What it costs

- A third-party replacement for a core system tool with unmaintained code

## Problems with the evidence

- Fixtures are created outside the timed closure, so after the first iteration the path no longer exists
- The same Command object accumulates arguments across iterations, so later iterations pass ever longer argument lists to both tools
- Measurements include process spawning for every tool; no rm version or OS stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | files                                     |4.9297ms|19.991ms|10.003ms|9.2056ms|
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md)

> | recursively nested folders                |4.9784ms|20.122ms|10.135ms|9.3328ms|
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md)

> | multiple deeply nested folders            |4.8809ms|19.504ms|10.308ms|9.2406ms|
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md)

> _numbers obtained on a Alienware M15 R6, at commit: `34e1e5a2`_
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md)

> `rmx` consistently scores better performance while offering the same API as GNU `rm`
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/README.md)

> let dir = n_files(black_box(500));     group.bench_function("rmx -rf", |b| {         b.iter(|| {             rmx.arg("-r")                 .arg("-f")                 .arg(dir.path())                 .output()                 .expect("to execute rmx");
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/benches/cli.rs)

> let mut rm = rm();
>
> — [github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113…](https://github.com/demfabris/rmx/blob/fc1386d7b7fece326ae0666a0b6bc3b50b113a12/benches/cli.rs)

</details>
