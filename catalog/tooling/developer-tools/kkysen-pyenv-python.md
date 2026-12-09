# pyenv-python (native pyenv python shim)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Native replacement for pyenv's Bash python shim; `python --version` took 11.6 ms instead of 258.4 ms, 22x faster, in the author's run.

| | |
|---|---|
| **Beats** | pyenv's own python shim ($PYENV_ROOT/shims/python), a Bash script that runs pyenv to pick the interpreter |
| **Claimed result** | python --version: 11.6 ms ± 1.6 ms (Rust shim) vs 258.4 ms ± 6.3 ms (pyenv shim), 22.19 ± 3.09 times faster |
| **Workload** | Start-up of `python --version` through each shim |
| **Metric** | Wall-clock time (hyperfine mean ± σ) |
| **Toolchain** | rustc 1.53.0 (from the shell prompt in the README) |
| **Measured** | 2021 |
| **Last commit** | 2022-03-23 |
| **Platforms** | Unix-like systems with pyenv |
| **Install** | cargo install pyenv-python |
| **Links** | [repository](https://github.com/kkysen/pyenv-python) · [documentation](https://docs.rs/pyenv-python) · [benchmark](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md) |

## Verdict

The README's hyperfine run has `python --version` through the Rust shim at 11.6 ms against 258.4 ms through pyenv's Bash shim, 22.19 ± 3.09 times faster, and the mechanism (one native binary reading PYENV_VERSION, .python-version and the global version file instead of spawning a Bash pipeline) explains it. pyenv's shims are still Bash, so the gap remains. The shim only covers that lookup, though: it takes the first line of the version file as-is and does not run pyenv hooks or plugins. The repository has not changed since 2022.

**Why tier C:** First-party hyperfine output with the rustc version shown in the prompt, but no hardware or pyenv version.

## Use it when

- Shell prompts or scripts call python many times and pyenv's shim latency shows
- You only use plain pyenv versions selected by PYENV_VERSION or version files

## Skip it when

- You rely on pyenv plugins or hooks (pyenv-virtualenv activation, exec hooks) or on several versions listed in one file
- You can call the interpreter by absolute path or use a virtualenv's bin directory directly

## How it is fast

A small Rust binary resolves the interpreter itself (PYENV_VERSION, then a .python-version file in the current directory or its parents, then $PYENV_ROOT/version) and execs it, instead of running pyenv's Bash shim and `pyenv exec` with their subprocesses.

## What it costs

- Re-implements part of pyenv's version selection, so behaviour can drift from pyenv
- Another binary to install on PATH ahead of pyenv's shims

## Problems with the evidence

- One hyperfine run on unstated hardware; pyenv's version is not given
- The shim reads only the first line of a version file, so pyenv's multi-version and prefix resolution are not reproduced
- Unmaintained since 2022

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> about 22x faster than `$PYENV_ROOT/shims/python --version`.
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md)

> Time (mean ± σ):      11.6 ms ±   1.6 ms    [User: 1.0 ms, System: 10.3 ms]
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md)

> Time (mean ± σ):     258.4 ms ±   6.3 ms    [User: 18.5 ms, System: 213.7 ms]
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md)

> 22.19 ± 3.09 times faster than '$PYENV_ROOT/shims/python --version'
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md)

> v0.4.0 via 🦀 v1.53.0 took 8s
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/README.md)

> let version = reader.lines().next().ok_or(ErrorKind::NotFound)??;
>
> — [github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a6…](https://github.com/kkysen/pyenv-python/blob/30b32cb602de3941e111330562072a66ec68172d/src/version.rs)

</details>
