# frum (Ruby version manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Rust Ruby version manager whose shell init is about 6x faster than rbenv's, while installing Ruby takes about as long (232.9 s vs 239.6 s).

| | |
|---|---|
| **Beats** | rbenv (with ruby-build) for shell init and for installing a Ruby |
| **Claimed result** | eval init: rbenv 49.5 ± 2.1 ms vs frum 8.1 ± 0.7 ms (6.14x); installing Ruby: rbenv 239628.1 ± 2030.2 ms vs frum 232944.6 ± 1224.0 ms (1.04 vs 1.01 relative to the pre-release build). Installation about 3% faster (derived from page data) |
| **Workload** | Evaluating each tool's shell-init output in a shell, and installing a Ruby version from source with each tool, timed with hyperfine. |
| **Metric** | time |
| **Measured** | 2021 |
| **Last commit** | 2021-11-29 |
| **Platforms** | macOS and Linux |
| **Install** | brew install frum, cargo install frum, or the AUR frum-bin package |
| **Links** | [repository](https://github.com/TaKO8Ki/frum) · [benchmark](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md) |

## Verdict

Shell startup holds up: `eval "$(frum init)"` took 8.1 ms against rbenv's 49.5 ms, the stated 6x. But the project's headline goal is 'blazing-fast Ruby installation', and its own installation benchmark has frum at 232.9 s against rbenv's 239.6 s, about 3% faster (derived from page data), because both spend the time compiling Ruby. The project has had no commits since 2021.

**Why tier C:** First-party hyperfine tables; no hardware, OS, Ruby version or build options are stated.

## Use it when

- Shell startup time matters and you switch Ruby versions with .ruby-version files

## Skip it when

- You want faster Ruby installs: compiling Ruby dominates and frum saves about 3%; prebuilt-binary installers avoid the compile
- You need an actively maintained tool: frum has been idle since 2021 (rbenv, mise or rv are maintained)

## How it is fast

frum init is a native binary printing a small shell snippet, where rbenv init runs a Bash script and sets up shims; installs download and build Ruby directly in Rust instead of going through ruby-build, but the compile dominates either way.

## What it costs

- Smaller plugin and community ecosystem than rbenv/ruby-build
- No Windows support despite the stated goal

## Problems with the evidence

- No hardware, OS, Ruby version or configure options stated
- Shell-init timing compares an eval of each tool's init output; per-command shim overhead is not measured
- Last commit November 2021

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> `eval "$(frum init)"` runs about 6 times faster than `eval "$(rbenv init -)"`.
>
> — [github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52…](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md)

> | `eval "$(rbenv init -)"` | 49.5 ± 2.1 | 46.2 | 57.2 | 6.14 ± 0.50 | | `eval "$(frum init)"` | 8.1 ± 0.7 | 7.0 | 11.8 | 1.00 ± 0.11 |
>
> — [github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52…](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md)

> | `rbenv` | 239628.1 ± 2030.2 | 237681.6 | 245162.6 | 1.04 ± 0.01 | | `frum` | 232944.6 ± 1224.0 | 230565.4 | 234863.5 | 1.01 ± 0.01 | | `frum` (pre-release) | 230366.5 ± 882.7 | 228454.2 | 232340.5 | 1.00 |
>
> — [github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52…](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md)

> - **Blazing-Fast Ruby Installation** - built with speed in mind
>
> — [github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52…](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md)

> - Pure Rust implementation not using `ruby-build`
>
> — [github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52…](https://github.com/TaKO8Ki/frum/blob/ffc76de236aae595f389de1c89c87ce996cd52c3/README.md)

> The purpose of this project is to make Ruby installation faster.
>
> — [users.rust-lang.org/t/frum-v0-1-0-beta-0-a-little-bit-fast-and-mode…](https://users.rust-lang.org/t/frum-v0-1-0-beta-0-a-little-bit-fast-and-modern-ruby-version-manager-written-in-rust/59036)

</details>
