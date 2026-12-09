# posh-tabcomplete (git tab completion for PowerShell)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (completions defined in nushell's completion format)` · `MIT OR Apache-2.0` · 🟡 stale

> Rust-backed tab completion for git, npm and cargo in PowerShell that loads about 6x faster than posh-git and completes about 2x faster.

| | |
|---|---|
| **Beats** | posh-git, the standard PowerShell module for git tab completion |
| **Claimed result** | Profile load: posh-tabcomplete 42ms vs posh-git 268ms (6.38x faster); completing 100 branches: 80ms vs 176ms (2.2x faster); raw hyperfine means: 250.5 vs 477.8 ms (pwsh alone 208.3 ms) and 589.0 vs 684.6 ms (baseline 508.1 ms) |
| **Workload** | pwsh -NoProfile starting a profile that loads each module, and a script that triggers git branch completion in a repository with 100 branches |
| **Metric** | wall time (hyperfine), with the bare pwsh baseline subtracted |
| **Toolchain** | pwsh 7.4.5; hyperfine |
| **Measured** | 2024-09-02 |
| **Last commit** | 2025-03-31 |
| **Platforms** | PowerShell 7 (pwsh) and Windows PowerShell on Windows, macOS and Linux |
| **Install** | cargo install posh-tabcomplete, then add its init line to $PROFILE |
| **Links** | [repository](https://github.com/domsleee/posh-tabcomplete) · [benchmark](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/README.md) |

## Verdict

With pwsh's own startup subtracted, loading posh-tabcomplete costs 42 ms against 268 ms for posh-git, and a git tab completion over 100 branches 80 ms against 176 ms; the raw hyperfine tables in the repository back this (250.5 vs 477.8 ms and 589.0 vs 684.6 ms against 208.3 and 508.1 ms baselines).

**Why tier C:** First-party; the hyperfine scripts and raw results are in the repository with the pwsh version, but no hardware or OS is stated.

## Use it when

- Shell startup time matters and you only need git (or npm/cargo) completions

## Skip it when

- You rely on posh-git's prompt status, which posh-tabcomplete does not provide
- You need alias completions, which it does not support

## How it is fast

A native binary does the completion work using nushell's completion definitions, so PowerShell loads a small shim instead of posh-git's large script module and does not run git-parsing PowerShell code on each Tab.

## What it costs

- Adds a 12 MB native binary

## Problems with the evidence

- The 268 ms figure does not exactly match the raw table (477.8 minus 208.3 is 269.5 ms, derived from page data)
- No hardware or OS stated; maintainer-run

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | `benchmark/init` - startup time                      | posh-tabcomplete: 42ms, posh-git: 268ms (6.38x faster) |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/README.md)

> | `benchmark/complete` - tab completion (100 branches) | posh-tabcomplete: 80ms, posh-git: 176ms (2.2x faster)  |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/README.md)

> pwsh version: 7.4.5
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File ./../profiles/ProfileBaseline.ps1`    | 208.3 ± 5.6 |    201.8 |    242.2 |        1.00 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File ./../profiles/ProfilePoshGit.ps1`     | 477.8 ± 7.7 |    468.1 |    512.6 | 2.29 ± 0.07 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File ./../profiles/ProfileTabComplete.ps1` | 250.5 ± 4.7 |    243.0 |    274.6 | 1.20 ± 0.04 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File CompleteBaseline.ps1`    | 508.1 ± 7.7 |    495.7 |    547.5 |        1.00 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File CompletePoshGit.ps1`     | 684.6 ± 8.5 |    670.9 |    726.7 | 1.35 ± 0.03 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> | `pwsh -NoProfile -File CompleteTabComplete.ps1` | 589.0 ± 9.5 |    575.1 |    643.5 | 1.16 ± 0.03 |
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

> file size: 12472832
>
> — [github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfd…](https://github.com/domsleee/posh-tabcomplete/blob/5f41d7c0327faa2e3c54b2bfde8620f5d1a67251/benchmark/all.md)

</details>
