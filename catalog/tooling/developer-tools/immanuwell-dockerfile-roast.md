# droast (Dockerfile linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Dockerfile linter with a Hadolint compatibility mode; in its own benchmark a 321-file scan took 0.98 s against 3.8 s for Hadolint, though Hadolint was also running ShellCheck on every RUN.

| | |
|---|---|
| **Beats** | Hadolint 2.14.0 (Haskell), the standard Dockerfile linter |
| **Claimed result** | 321 real-world Dockerfiles, 49,563 lines, one process per scan, SARIF output: median full-corpus scan droast 984.5 ms vs Hadolint 3,844 ms; p95 1,085 ms vs 4,615 ms; 326.1 vs 83.5 files per second. About 3.9x faster (ratio derived from page data); binary 7.51 MB vs 54.73 MB |
| **Workload** | Lint a fixed, lexically sorted corpus of 321 Dockerfiles from public repositories in a single invocation of each tool, configuration neutralized and SARIF serialization included; three warm-up scans, then 10 interleaved measured scans with the order reversed each iteration |
| **Metric** | wall time (median per full-corpus scan) |
| **OS** | Ubuntu 24.04.4 LTS, x86-64 |
| **Toolchain** | droast 1.4.4 (release build), Hadolint 2.14.0 |
| **Measured** | 2026-07-19 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS binaries, a Wasmer package, a VS Code extension with the binary bundled, a Neovim plugin and a GitHub Action |
| **Install** | brew install droast, cargo install dockerfile-roast, or the install script |
| **Links** | [repository](https://github.com/immanuwell/dockerfile-roast) · [documentation](https://github.com/immanuwell/dockerfile-roast/blob/main/DOCS.md) · [benchmark](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md#comparison-with-other-tools) |

## Verdict

The README's numbers are self-consistent: on 321 real-world Dockerfiles (49,563 lines) the median full-corpus scan took 984.5 ms for droast 1.4.4 and 3,844 ms for Hadolint 2.14.0, about 3.9x. But the two tools did different work. Hadolint always runs ShellCheck over the shell code in RUN instructions, while droast's ShellCheck analysis is off by default and the benchmark script ran it with an empty config. The README itself says findings are not comparable because rule sets and shell-analysis coverage differ. So this is a default-settings comparison, not the same lint done faster.

**Why tier C:** First-party. The benchmark script and a pinned corpus manifest are in the repository, and the tool versions and OS are stated, but the CPU and machine are not.

## Use it when

- Linting many Dockerfiles in CI or editor integrations where per-run latency matters
- Migrating from Hadolint: it reads .hadolint.yaml and maps DL rules in its compatibility mode

## Skip it when

- You rely on ShellCheck findings inside RUN instructions and do not want to install and enable ShellCheck separately for droast
- A single Dockerfile per run, where both finish in well under a second

## How it is fast

droast is a single native Rust binary that parses and checks Dockerfiles itself and, by default, skips shell analysis. Hadolint parses into an AST and runs the ShellCheck library over the shell code in each RUN instruction, which is the main extra work in its time.

## What it costs

- Different rule set and IDs (DF####) from Hadolint, with DL aliases only for equivalent checks
- Enabling shell analysis requires a separately installed ShellCheck executable

## Problems with the evidence

- Hadolint runs ShellCheck on RUN instructions as part of every scan; droast's ShellCheck mode was off, so the 3.9x is not like-for-like
- Speed and binary size only; the README says detection quality and finding totals are not comparable
- First-party; the CPU and machine are not stated
- Measured with droast 1.4.4; the repository is now at 1.8.0

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The comparison used droast 1.4.4 and Hadolint 2.14.0 on Ubuntu 24.04.4 LTS x86-64.
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md)

> Both tools scanned the same lexically sorted set of 321 real-world Dockerfiles containing 49,563 lines. Each tool received three untimed warm-up scans followed by 10 measured scans. Runs were interleaved, and the execution order was reversed on every iteration to reduce ordering bias. One process invocation scanned the entire corpus, configuration was neutralized, and SARIF serialization was inclu…
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md)

> | median full-corpus scan | 984.5 ms | 3,844 ms | | p95 full-corpus scan | 1,085 ms | 4,615 ms | | files per second | 326.1 | 83.5 | | lines per second | 50,343 | 12,894 | | Linux x86-64 binary | 7.51 MB | 54.73 MB |
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md)

> The benchmark measures execution speed and binary size, not detection quality. Finding totals are not directly comparable because the tools have different rule sets, severities, shell-analysis coverage, and parser behavior.
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md)

> When ShellCheck is installed, `mode = "auto"` also analyzes shell-form `RUN` instructions and script heredocs, reporting native `SC####` IDs with Dockerfile source locations. The default is `off`;
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/README.md)

> droast_cmd=(   "$droast_bin"   --config /dev/null   --format sarif   --no-roast   --no-fail   --check-dockerignore=false   "${corpus_files[@]}" )
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/corpus/benchmark.sh)

> hadolint_cmd=(   "$hadolint_bin"   --config "$benchmark_dir/hadolint-empty.yaml"   --no-fail   --format sarif   "${corpus_files[@]}" )
>
> — [github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d626…](https://github.com/immanuwell/dockerfile-roast/blob/4f0b98067e524174c52d6265ad3181f94e681bf6/corpus/benchmark.sh)

> The linter parses the Dockerfile into an AST and performs rules on top of the AST. It stands on the shoulders of [ShellCheck][] to lint the Bash code inside `RUN` instructions.
>
> — [github.com/hadolint/hadolint/blob/4c99fc1cc39bd8611a64b8b8c299c5a6f…](https://github.com/hadolint/hadolint/blob/4c99fc1cc39bd8611a64b8b8c299c5a6fb77f5b1/README.md)

</details>
