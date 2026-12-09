# Rustbin (rustup and cargo/rustc shims packaged for pip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Ships rustup and its cargo/rustc proxies as a Python package, launched by a tiny Rust exec shim instead of Python console-script wrappers.

| | |
|---|---|
| **Beats** | A Python [project.scripts] console-script launcher |
| **Claimed result** | Less than a millisecond shim overhead vs ~105ms for a python script; 31.2 ms through the shim vs 30.6 ms direct (about 0.6 ms overhead, derived from page data) |
| **Workload** | Launching cargo through the venv shim vs calling rustup directly |
| **Metric** | Wall time per invocation (hyperfine mean) |
| **Toolchain** | hyperfine -w 50 -r 100 -N, pinned with taskset |
| **Last commit** | 2026-11-12 |
| **Platforms** | PyPI wheels bundling rustup for supported targets |
| **Install** | pip install rustbin |
| **Links** | [repository](https://github.com/brokensource/rustbin) · [documentation](https://pypi.org/project/rustbin/) · [benchmark](https://github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d3593345a14626/readme.md) |

## Verdict

The hyperfine runs show the Rust shim adding about 0.6 ms (31.2 ms through .venv/bin/cargo vs 30.6 ms calling rustup directly, derived) with pinned CPU, warmup and 100 runs. The ~105 ms figure for a Python console-script launcher is stated but not measured on the page, so the size of the saving rests on that unmeasured number. A Python entry point does pay interpreter startup on every call, so the direction is credible.

**Why tier C:** First-party hyperfine output with the full command line, but no hardware stated and no measurement of the Python-script baseline.

## Use it when

- You want a Rust toolchain installed via pip/uv in a venv and call cargo/rustc often (e.g. in build scripts)

## Skip it when

- rustup is already installed system-wide
- Your platform has no prebuilt wheel: the source build ships without rustup or shims

## How it is fast

Each proxy is a small compiled binary that sets RUSTUP_FORCE_ARG0 and exec()s the bundled rustup-init, so no Python interpreter starts on each cargo/rustc call.

## What it costs

- Large wheels that bundle rustup per platform

## Problems with the evidence

- The ~105 ms Python-launcher figure is not measured on the page

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> > ✅ Less than a millisecond overhead, compared to ~105ms for a python script
>
> — [github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d359…](https://github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d3593345a14626/readme.md)

> $ RUSTUP_FORCE_ARG0=cargo hyperfine /bin/rustup   Time (mean ± σ):      30.6 ms ±   0.8 ms
>
> — [github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d359…](https://github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d3593345a14626/readme.md)

> $ hyperfine .venv/bin/cargo   Time (mean ± σ):      31.2 ms ±   0.4 ms
>
> — [github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d359…](https://github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d3593345a14626/readme.md)

> nice -20 taskset -c 2 hyperfine -w 50 -r 100 -N (command)
>
> — [github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d359…](https://github.com/brokensource/rustbin/blob/3bc7f605190ffbd702ff9d5911d3593345a14626/readme.md)

</details>
