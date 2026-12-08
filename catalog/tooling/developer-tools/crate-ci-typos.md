# typos (source-code spell checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread.

| | |
|---|---|
| **Beats** | codespell 2.0.0 on Python 3.8.5, the established source-code spell checker |
| **Claimed result** | Mean wall-clock time, typos 0.4.0 vs codespell 2.0.0: Linux source tree 12.914 s vs 64.360 s, Linux after a build 12.370 s vs 61.855 s, ripgrep source tree 0.047 s vs 0.251 s, ripgrep after a build 0.049 s vs 0.306 s; about 5.0x to 6.2x faster (derived from page data). typos --threads 1: 23.329 s on the Linux tree and 0.071 s on ripgrep, 2.8x and 3.5x faster than codespell (derived from page data). Misspell in Go took 23.293 s on the Linux tree. An earlier 2019 run of typos 0.1.4 against codespell 1.15.0 on the ripgrep tree: 124.3 ms vs 647.2 ms |
| **Workload** | Spell-checking whole source trees: the Linux kernel at commit b5fc7a89e58b and ripgrep at 973de50c9ef4, each as a clean checkout and after a build; hyperfine with one warm-up run, mean of 10 or more runs |
| **Metric** | time |
| **OS** | Linux (machine named epage-11562; not otherwise described) |
| **Toolchain** | typos-cli 0.4.0 built with cargo install on cargo 1.52.0 (release profile); codespell 2.0.0 on Python 3.8.5 |
| **Measured** | 2021-05-21 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS and Windows binaries; a GitHub Action and a pre-commit hook |
| **Install** | cargo install --locked typos-cli (or a release binary, brew install typos-cli, or the crate-ci/typos GitHub Action) |
| **Links** | [repository](https://github.com/crate-ci/typos) · [documentation](https://github.com/crate-ci/typos/blob/master/docs/reference.md) · [benchmark](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md) |

## Verdict

In the project's own hyperfine shootout typos 0.4.0 checked the Linux kernel tree in 12.914 s against codespell's 64.360 s and ripgrep's tree in 0.047 s against 0.251 s, about 5.0x to 6.2x faster across four fixtures; on one thread the gap was 2.8x to 3.5x (derived from page data). But that run is from May 2021, with typos 0.4.0 and codespell 2.0.0 (typos is now at 1.53.0), on unstated hardware, and the two tools do not check the same set of files or words.

**Why tier C:** First-party; the benchsuite scripts that download each tool, fetch the fixtures and run hyperfine are in the repository and the tool and cargo versions are stated, but the machine is identified only by a host name.

## Use it when

- Spell-checking a large repository or monorepo on every pull request
- Code in camelCase or snake_case, which typos splits into words and codespell does not
- You want gitignored build output skipped without extra configuration

## Skip it when

- Your project relies on codespell's larger corrections list or its existing ignore configuration: the dictionaries differ, so findings will change
- Small repositories, where both tools finish in well under a second

## How it is fast

typos is a compiled binary that walks the tree in parallel with the ignore crate (the walker behind ripgrep), skipping hidden and gitignored files, and splits identifiers into words (camelCase and snake_case) that it looks up in a dictionary of known misspellings compiled into the binary. codespell is a Python program that reads each file and runs regular expressions over it on a single thread.

## What it costs

- A correction dictionary of known misspellings, not a full dictionary: words not on its list pass unchecked
- Different configuration and ignore syntax from codespell when migrating

## Problems with the evidence

- First-party benchmark from May 2021 with typos 0.4.0 and codespell 2.0.0; both have had many releases since and the table has not been rerun
- The hardware is not stated beyond a machine name
- The tools do different work: typos respects .gitignore and splits identifiers, codespell does neither, so they do not read the same files or report the same words
- Half of typos' lead on the Linux tree comes from threads: with --threads 1 it took 23.329 s, against 12.914 s with its default thread count

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> - Fast enough to run on monorepos
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/README.md)

> - typos-cli 0.4.0 w/ cargo 1.52.0 (69767412a 2021-04-21)
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> - codespell 2.0.0 w/ Python 3.8.5
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> linux_clean: linux b5fc7a89e58bcc059a3d5e4db79c481fb437de59
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos ./linux_clean` | 12.914 ± 0.032 | 12.868 | 12.989 | 3.23 ± 1.19 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos --threads 1 ./linux_clean` | 23.329 ± 0.477 | 22.036 | 23.812 | 5.83 ± 2.15 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./misspell_go/bin/misspell ./linux_clean` | 23.293 ± 0.860 | 22.297 | 25.173 | 5.82 ± 2.15 | | `./codespell/bin/codespell ./linux_clean` | 64.360 ± 1.851 | 62.312 | 68.605 | 16.08 ± 5.94 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos ./linux_built` | 12.370 ± 0.092 | 12.285 | 12.604 | 1.55 ± 0.37 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./codespell/bin/codespell ./linux_built` | 61.855 ± 1.758 | 59.225 | 65.833 | 7.77 ± 1.87 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos ./ripgrep_clean` | 0.047 ± 0.003 | 0.043 | 0.057 | 1.10 ± 0.07 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos --threads 1 ./ripgrep_clean` | 0.071 ± 0.002 | 0.068 | 0.078 | 1.65 ± 0.08 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./codespell/bin/codespell ./ripgrep_clean` | 0.251 ± 0.010 | 0.239 | 0.270 | 5.88 ± 0.30 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos ./ripgrep_built` | 0.049 ± 0.003 | 0.046 | 0.062 | 1.10 ± 0.07 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./codespell/bin/codespell ./ripgrep_built` | 0.306 ± 0.007 | 0.296 | 0.317 | 6.86 ± 0.24 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2021-05-21-epage-11562.md)

> | `./typos/bin/typos ./ripgrep_clean` | 124.3 ± 4.1 | 117.2…133.5 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2019-11-02-Nightblood.md)

> | `./codespell/bin/codespell ./ripgrep_clean` | 647.2 ± 31.8 | 573.3…677.5 |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2019-11-02-Nightblood.md)

> These are the results as of 2019-11-02
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2019-11-02-Nightblood.md)

> - codespell 1.15.0 w/ Python 3.5.2
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/benchsuite/runs/2019-11-02-Nightblood.md)

> hyperfine --warmup 1 -i
>
> — [github.com/crate-ci/typos/blob/54953c263a990e0efd38a0fff6a73b67ebba…](https://github.com/crate-ci/typos/blob/54953c263a990e0efd38a0fff6a73b67ebba9fbe/benchsuite/benchsuite.sh)

> | Respect gitignore | Yes                | ?                               | No          | No          | No         |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/docs/comparison.md)

> | CamelCase      | Yes                   | ?                               | No          | Yes         | No         |
>
> — [github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6c…](https://github.com/crate-ci/typos/blob/60a2afeaf487a76eaa8b72f1dae230838b6cd720/docs/comparison.md)

</details>
