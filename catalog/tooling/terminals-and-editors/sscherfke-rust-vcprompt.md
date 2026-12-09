# rust-vcprompt (version-control shell prompt, against Python git-prompt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟡 stale

> A small Rust program that prints git or hg status for a shell prompt in about 12-24 ms, against at least 50 ms for the Python git-prompt.

| | |
|---|---|
| **Beats** | The Python git-prompt (oh-my-zsh's git-prompt plugin) and similar Python prompt scripts |
| **Claimed result** | Prompt time on the author's machine: ~12ms in smaller repos and ~24ms in repos with thousands of commits, against at least 50ms for the Python implementations; about 2x to 4x (derived from page data) |
| **Workload** | Rendering a shell prompt segment with git branch and status |
| **Metric** | wall-clock time per prompt (ms) |
| **Measured** | 2017-06-21 |
| **Last commit** | 2023-07-27 |
| **Platforms** | Unix shells (bash, zsh) with git or hg installed |
| **Install** | cargo install vcprompt |
| **Links** | [repository](https://github.com/sscherfke/rust-vcprompt) · [documentation](https://docs.rs/crate/vcprompt) · [benchmark](https://github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a45ef6280489efd/README.md) |

## Verdict

The README gives only rough 'on my machine' figures, about 12 to 24 ms against at least 50 ms for Python, and says the original C vcprompt performs about the same. Both it and the Python scripts shell out to git status, so the difference is mostly interpreter start-up.

**Why tier D:** Approximate first-party figures with no setup, hardware or method.

## Use it when

- Your synchronous prompt calls a Python helper and you notice the lag

## Skip it when

- You already use the C vcprompt, which the README says performs comparably
- You want an asynchronous or full-featured prompt such as starship or powerlevel10k

## How it is fast

It is a native binary that runs git status once and formats the result, so it skips the Python interpreter start-up that dominates the Python prompt helpers.

## What it costs

- Fewer version-control systems than the C vcprompt
- Still forks git for each prompt

## Problems with the evidence

- Approximate numbers from one unnamed machine in 2017
- The baseline is a Python script, not the shell-native prompts most people use now

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Rust-vcprompt is way faster than the Python git-prompt (and similar Python scripts). On my machine it takes ~12ms for smaller repos and ~24ms for repos with thousands of commits while the Python implementations need at least 50ms.
>
> — [github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a4…](https://github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a45ef6280489efd/README.md)

> The C implementation has a comparable performance to rust-vcprompt and also supports more VCS.
>
> — [github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a4…](https://github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a45ef6280489efd/README.md)

> /// Run `git status` and return its output.
>
> — [github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a4…](https://github.com/sscherfke/rust-vcprompt/blob/ac31eed5fcd9c763ec9542944a45ef6280489efd/src/git.rs)

</details>
