# starship (cross-shell prompt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `ISC` · 🟢 active

> Cross-shell prompt billed as blazing-fast; in zsh-bench it added 35 ms per command in a git repo, 7x a plain vcs_info prompt and 19x powerlevel10k.

| | |
|---|---|
| **Beats** | A native zsh prompt: a vcs_info prompt showing the git branch (zsh-bench's git-branch config), with powerlevel10k and the agnoster theme alongside as full git-status prompts |
| **Claimed result** | Starship README: the minimal, blazing-fast, and infinitely customizable prompt for any shell; it's fast, really really fast. zsh-bench raw results, git repo with 1,000 directories and 10,000 files: command lag (Enter on an empty line to the next prompt) starship 35.402 ms vs git-branch (vcs_info) 4.972 ms, agnoster 24.366 ms and powerlevel10k 1.854 ms; first prompt lag 41.146 ms vs 15.853 (git-branch) and 1.888 (powerlevel10k). Normalized to the 10 ms threshold, starship's command lag is 354% against 50% for git-branch. Starship spawned 158 clones per prompt under the benchmark. Starship's command lag is 7.1x git-branch's and 19.1x powerlevel10k's (derived from page data). |
| **Workload** | zsh-bench: an interactive zsh login shell in a virtual TTY inside a Docker container, prompt configured by one line (eval "$(starship init zsh)") in a git repository of 1,000 directories and 10,000 files with the untracked cache on (git status 16 ms); measures first prompt lag, first command lag, command lag and input lag |
| **Metric** | latency (ms, lower is better) |
| **Hardware** | AMD Ryzen Threadripper 3970X, NVMe storage |
| **OS** | Ubuntu 22.04 (Docker) |
| **Toolchain** | starship release binary from starship.rs/install.sh on the run date (version not recorded; 1.13.x was current); zsh from Ubuntu 22.04 |
| **Measured** | 2023-02-27 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS, Windows, BSDs; bash, zsh, fish, PowerShell, nushell, elvish, xonsh and other shells |
| **Install** | cargo install starship --locked, curl -sS https://starship.rs/install.sh \| sh, or your package manager |
| **Links** | [repository](https://github.com/starship/starship) · [documentation](https://starship.rs/) · [benchmark](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md) |

## Verdict

Starship's README calls it blazing-fast, but the only published measurement against shell-native prompts, zsh-bench on a Threadripper 3970X, had it adding 35.4 ms to every command in a 10,000-file git repository: seven times the 4.97 ms of a plain vcs_info branch prompt, 19 times powerlevel10k's 1.85 ms, and more than the shell-script agnoster theme's 24.4 ms. The run is from February 2023; starship moved git_status to gitoxide in 1.23.0 (April 2025) and no newer comparison has been published.

**Why tier B:** Independent of starship, with the benchmark code, configs, Docker image (Ubuntu 22.04), machine and raw results public. The author maintains powerlevel10k, a competing prompt, and the starship version is whatever its install script fetched on the run date (not recorded).

## Use it when

- You want one prompt configuration across bash, zsh, fish, PowerShell and nushell, and a few tens of milliseconds per prompt is acceptable
- Your shell's native prompt options are written in slow shell script (bash or PowerShell prompt frameworks), which zsh-bench did not measure

## Skip it when

- You use zsh and care about prompt latency in git repositories: powerlevel10k measured about 2 ms of command lag where starship took 35
- You work in very large repositories, where every prompt waits for the git status scan

## How it is fast

Starship is a single native binary that renders the prompt's modules in parallel on a rayon thread pool. That makes it fast compared with prompt frameworks written in slow shell script, but each prompt still pays a fork+exec of starship itself plus whatever commands the modules run (git, language version probes), which zsh-native prompts like powerlevel10k avoid with an in-process daemon (gitstatus) and asynchronous rendering.

## What it costs

- An external process per prompt, plus any commands its modules run
- The shell waits for the starship process to finish all modules before it shows the prompt

## Problems with the evidence

- One benchmark run, from February 2023, with the starship version of that day; starship 1.23.0 (April 2025) moved git_status and git_metrics to gitoxide, which may have cut the cost, and no newer comparison has been published
- The benchmark's author develops powerlevel10k, the fastest prompt in the table
- Only zsh was measured; starship's speed relative to bash or fish prompt frameworks has no published numbers
- Latencies are for a 10,000-file repository with the untracked cache on; outside git repositories the gap is smaller

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> **The minimal, blazing-fast, and infinitely customizable prompt for any shell!**
>
> — [github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59…](https://github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59ec0868b/README.md)

> - **Fast:** it's fast – _really really_ fast!
>
> — [github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59…](https://github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59ec0868b/README.md)

> | [git-branch](https://github.com/romkatv/zsh-bench/tree/master/configs/git-branch) | ❌ | ❌ | ❌ | ❌ | ✔️ | 32%<br>🟢 | 11%<br>🟢 | 50%<br>🟢 | 1%<br>🟢 |
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> | [starship](https://github.com/romkatv/zsh-bench/tree/master/configs/starship) | ❌ | ❌ | ❌ | ❌ | ✔️ | 82%<br>🟡 | 28%<br>🟢 | 354%<br>🔴 | 1%<br>🟢 |
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> The git repo used by the benchmark has 1,000 directories and 10,000 files in it. Not too few, not too many. All benchmarks ran with untracked cache enabled. Wall time of `git status` stood at 16ms.
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> Under the benchmark conditions starship [clones](https://man7.org/linux/man-pages/man2/clone.2.html) 158 times! That's costly.
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> | **command lag**       |                                            10 |
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> - Fast desktop machine (all benchmark results inlined in this document are from this run):   - Date: 2023-02-27.   - OS: Ubuntu 22.04.   - CPU: AMD Ryzen Threadripper 3970x.   - Storage: NVMe M.2.
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/README.md)

> ==> setting up user zsh-bench with git-branch ... ==> benchmarking login shell of user zsh-bench ... creates_tty=0 has_compsys=0 has_syntax_highlighting=0 has_autosuggestions=0 has_git_prompt=1 first_prompt_lag_ms=15.853 first_command_lag_ms=16.052 command_lag_ms=4.972
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/doc/linux-desktop.txt)

> ==> setting up user zsh-bench with agnoster ... ==> benchmarking login shell of user zsh-bench ... creates_tty=0 has_compsys=0 has_syntax_highlighting=0 has_autosuggestions=0 has_git_prompt=1 first_prompt_lag_ms=32.555 first_command_lag_ms=32.743 command_lag_ms=24.366
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/doc/linux-desktop.txt)

> ==> setting up user zsh-bench with starship ... ==> benchmarking login shell of user zsh-bench ... creates_tty=0 has_compsys=0 has_syntax_highlighting=0 has_autosuggestions=0 has_git_prompt=1 first_prompt_lag_ms=41.146 first_command_lag_ms=41.391 command_lag_ms=35.402
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/doc/linux-desktop.txt)

> ==> setting up user zsh-bench with powerlevel10k ... ==> benchmarking login shell of user zsh-bench ... creates_tty=0 has_compsys=0 has_syntax_highlighting=0 has_autosuggestions=0 has_git_prompt=1 first_prompt_lag_ms=1.888 first_command_lag_ms=20.640 command_lag_ms=1.854
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/doc/linux-desktop.txt)

> ==> starting ubuntu:22.04 in docker ...
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/doc/linux-desktop.txt)

> starship="$(curl -fsSL https://starship.rs/install.sh)"
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/internal/install-deps)

> autoload -Uz vcs_info precmd() vcs_info PS1='%~$vcs_info_msg_0_ '
>
> — [github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758…](https://github.com/romkatv/zsh-bench/blob/28b1b1bc888159f0a2cf50f9d29381758341aba1/configs/git-branch/skel/.zshrc)

> * use `gitoxide` for `git_status` and `git_metrics` modules
>
> — [github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59…](https://github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59ec0868b/CHANGELOG.md)

> ## [1.23.0](https://github.com/starship/starship/compare/v1.22.1...v1.23.0) (2025-04-27)
>
> — [github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59…](https://github.com/starship/starship/blob/f60930caab1ddd0bce316151edc8cbe59ec0868b/CHANGELOG.md)

</details>
