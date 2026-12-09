# shuck (shell script linter and formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Shell linter, formatter and language server in Rust aligned with ShellCheck's rules; 12x-76x faster than ShellCheck across nine repositories in its own run, 39x overall.

| | |
|---|---|
| **Beats** | ShellCheck 0.11.0 (Haskell) with every optional check enabled (--enable=all --severity=style) |
| **Claimed result** | Repository corpus (9 repos, 7,671 files, 614,131 lines), hyperfine mean, shuck 0.0.31 --no-cache --select ALL vs ShellCheck 0.11.0: total 3.583 s vs 139.513 s (speedupRatio 38.935); bitnami/containers 0.906 s vs 57.911 s (63.89); acme.sh 0.327 s vs 24.732 s (75.52); nvm 0.832 s vs 10.117 s (12.157). Five-script snapshot (10,671 lines, shuck 0.0.8): 0.0562 s vs 7.946 s (speedupRatio 141.353); pyenv-python-build 0.0252 s vs 0.0333 s. README: ~20-100x faster than ShellCheck |
| **Workload** | Linting whole shell-script repositories (Bash-it, SlackBuilds, acme.sh, bats-core, bitnami/containers, neofetch, nvm, super-linter, airgeddon) with the same file list passed to both tools through xargs; shuck with all rules and its cache disabled, ShellCheck with all optional checks and without -x; 1 warm-up and 3 measured runs. A separate snapshot times five large single scripts with 3 warm-ups and 10 runs |
| **Metric** | wall time (hyperfine mean); user and system CPU time |
| **Hardware** | Apple M5 Max |
| **OS** | macOS 26.4 |
| **Toolchain** | shuck 0.0.31 (repository corpus) and 0.0.8 (script snapshot) release builds; ShellCheck 0.11.0; hyperfine 1.20.0 |
| **Measured** | 2026-05-03 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Prebuilt binaries for macOS (aarch64) and Linux (x86_64); PyPI, Homebrew tap, Cargo and Nix; a language server and a GitHub Action |
| **Install** | cargo install shuck-cli (or pip install shuck-cli, or brew install ewhauser/tap/shuck-cli) |
| **Links** | [repository](https://github.com/ewhauser/shuck) · [documentation](https://ewhauser.github.io/shuck/) · [benchmark](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json) |

## Verdict

The README says shuck is ~20-100x faster than ShellCheck. Its own May 2026 whole-repository run on an Apple M5 Max (9 repositories pinned at commits, 7,671 files, 614k lines) has shuck 0.0.31 at 3.58 s against ShellCheck's 139.51 s, 38.9x overall, ranging from 12.2x on nvm to 75.5x on acme.sh, so the top of the headline range is not reached on real repositories; shuck uses several cores, and in CPU time the overall gap is about 20x (derived from page data). A smaller April 2026 five-script snapshot gives 141x overall, but almost all of it is one script (nvm.sh) and another took 25 ms against 33 ms, 1.3x.

**Why tier A:** Public make targets and hyperfine methodology, corpus repositories pinned at commit SHAs, tool versions, CPU and OS recorded in the checked-in results. First-party: shuck's author ran both snapshots on his own machine.

## Use it when

- Linting repositories with hundreds or thousands of shell scripts in CI, where ShellCheck takes tens of seconds to minutes
- Editor diagnostics and formatting from one tool, with ShellCheck-style suppression comments understood

## Skip it when

- You need ShellCheck's exact diagnostics: shuck is a clean-room implementation and its rules are aligned, not identical
- A few small scripts, where ShellCheck already returns in a fraction of a second

## How it is fast

shuck parses shell with its own Rust parser, builds a semantic model per file and runs its rules natively, checking files in parallel with rayon; it also keeps a result cache, which the benchmark disabled. ShellCheck is a Haskell program that runs one file at a time in a single process, and its data-flow analysis can blow up on some large scripts (nvm.sh took it 6.9 s alone), which is where the largest ratios come from.

## What it costs

- Rule set and messages differ from ShellCheck's; projects relying on specific SC codes should check coverage
- Young project with frequent releases

## Problems with the evidence

- First-party, on one Apple M5 Max; shuck has moved from 0.0.31 to 0.2.x since the run
- shuck runs on several cores against ShellCheck's one: total CPU time was about 7.0 s against 137.9 s, about 20x (derived from page data)
- The 141x five-script figure is dominated by nvm.sh, on which ShellCheck took 6.9 s; one script showed only 1.3x
- ShellCheck ran without -x (no following of sourced files), matching its default

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> - High performance — ~20-100x faster than ShellCheck
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/README.md)

> "label": "Apple M5 Max local snapshot", "os": "macOS 26.4", "arch": "arm64", "cpu": "Apple M5 Max"
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "shuck": "shuck 0.0.31", "hyperfine": "hyperfine 1.20.0", "shellcheck": "0.11.0"
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "warmupRuns": 1, "measuredRuns": 3, "shuckCommand": "xargs shuck check --no-cache --select ALL <filelist>", "comparisonCommand": "xargs shellcheck --enable=all --severity=style <filelist>"
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> shellcheck runs without -x, matching its default behavior.
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "repoCount": 9, "totalFiles": 7671, "totalLines": 614131, "shuckTotalSeconds": 3.583174317673334, "comparisonTotalSeconds": 139.51320398267336, "speedupRatio": 38.93564521674279
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "generatedAt": "2026-05-03T04:29:53Z"
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shuck", "command": "shuck", "meanSeconds": 0.9063673931733334,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shellcheck", "command": "shellcheck", "meanSeconds": 57.911236156840005,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "relativeToShuck": 63.89377706327646
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shuck", "command": "shuck", "meanSeconds": 0.3274854136133334,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shellcheck", "command": "shellcheck", "meanSeconds": 24.732101246946666,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "relativeToShuck": 75.521230011631
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shuck", "command": "shuck", "meanSeconds": 0.8322489035000001,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "tool": "shellcheck", "command": "shellcheck", "meanSeconds": 10.117963361166666,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "relativeToShuck": 12.15737661968174
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/repo-corpus-local.json)

> "shuck": "shuck 0.0.8", "hyperfine": "hyperfine 1.20.0", "shellcheck": "0.11.0"
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> "shuckMeanSeconds": 0.056213762420000014, "comparisonMeanSeconds": 7.946037716719999, "speedupRatio": 141.35395630257472,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> "bytes": 325662, "lines": 10671, "fixtureCount": 5,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> "command": "shuck/pyenv-python-build", "meanSeconds": 0.025292693319999997,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> "command": "shellcheck/pyenv-python-build", "meanSeconds": 0.033327972520000006,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> "command": "shellcheck/nvm", "meanSeconds": 6.9354836333000005,
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/website/generated/benchmarks/local-m5-max.json)

> rayon = { workspace = true }
>
> — [github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c6755…](https://github.com/ewhauser/shuck/blob/a38852e92aff3e3d1a64ae8358602f4c675576bd/crates/shuck-cli/Cargo.toml)

</details>
