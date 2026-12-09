# fnm (Fast Node Manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (until its 2020 rewrite, Reason/OCaml)` · `GPL-3.0` · 🟢 active

> Rust Node.js version manager; independent runs put its shell start-up and version switching 26x-51x faster than nvm's, though it installed Node.js slower.

| | |
|---|---|
| **Beats** | nvm (the Bash Node.js version manager, sourced from the shell's rc file), for shell start-up, switching Node.js versions and running node in a pinned project |
| **Claimed result** | fnm launch post (Reason/OCaml version, before the Rust rewrite): ~40x faster than NVM; NVM's test case was around 600ms, fnm's around 15ms. Independent run (M3 Max, macOS), nvm vs fnm: version switch zsh cold 508 vs 10 ms (fnm is 50.8x faster), bash cold 288 vs 11 ms (26.1x), bash warm 148 vs 4 ms (37.0x), zsh warm 217 vs 5 ms (43.4x); zsh shell start-up 543 vs 11 ms; seven-step workflow zsh cold 4215 vs 261 ms (16.1x), bash warm 1922 vs 192 ms (10.0x). pnpm benchmark (fnm 1.39.0, nvm 0.41.0): run node in a pinned project 3.97 vs 45.06 ms; install Node.js clean 2395.34 vs 1835.71 ms and from a warm store 2478.31 vs 1536.47 ms, so fnm is slower at installing. Start-up ratio 49x and run-in-project ratio 11x (derived from page data) |
| **Workload** | Shell overhead of a Node.js version manager: a fresh zsh or bash process that loads the manager and switches to one of Node 18.17.0, 20.10.0 or 24.3.0 (hyperfine, 5 warm-ups, 25 runs per version); a zsh start-up that sources an rc file with the manager's init; a scripted workflow of opening shells, changing between three projects pinned to different versions and running node. pnpm's run: fnm exec -- node --version against nvm use plus node --version in a pinned project (fastest of 10), and installing Node.js 24 once with a clean and a warm download store. |
| **Metric** | wall time (ms, lower is better) |
| **Hardware** | Independent run: MacBook Pro 16-inch, M3 Max, 48 GB RAM. pnpm benchmark: GitHub Actions ubuntu-latest runner. Launch post: a MacBook Pro |
| **OS** | macOS 15.5 (Darwin 24.5.0) with bash 3.2.57 and zsh 5.9 with oh-my-zsh; pnpm benchmark on Ubuntu (GitHub-hosted runner) with Bash 5 |
| **Toolchain** | fnm and nvm versions not recorded in the 2025 run (fnm 1.38.x was current); fnm 1.39.0 and nvm 0.41.0 in pnpm's benchmark; current fnm 1.39.0 |
| **Measured** | 2025-07-03 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux, macOS and Windows; bash, zsh, fish, PowerShell and Windows Command Prompt |
| **Install** | curl -fsSL https://fnm.vercel.app/install \| bash, brew install fnm, winget install Schniz.fnm, or cargo install fnm; then add eval "$(fnm env --use-on-cd)" to the shell rc file |
| **Links** | [repository](https://github.com/Schniz/fnm) · [documentation](https://github.com/Schniz/fnm/blob/master/docs/commands.md) · [benchmark](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md) |

## Verdict

fnm's 2019 launch post claimed about 40x faster than nvm from a ten-run test of initializing and switching versions (600 ms against 15 ms), when fnm was still written in Reason/OCaml. An independent hyperfine run in July 2025 against nvm on an M3 Max found the Rust fnm 26x to 51x faster at loading and switching versions, 49x faster to start a zsh shell, and 10x to 16x faster across a seven-step workflow; pnpm's December 2026 benchmark has fnm running node in a pinned project in 3.97 ms against nvm's 45.06 ms. The claim holds for the version manager's own overhead. It is narrow: fnm was slower than nvm at downloading and installing Node.js in pnpm's run, and the node binary it selects is the same.

**Why tier B:** Two measurements independent of fnm's author: a public hyperfine suite with the machine, OS, shells and Node versions stated (fnm and nvm versions not recorded), and pnpm's benchmark repository with fnm 1.39.0 and nvm 0.41.0 named. pnpm now ships its own Node.js version switching, so it is a competitor, and its runner hardware is only GitHub's ubuntu-latest.

## Use it when

- You open many shells (terminal tabs, editor terminals, tmux panes, scripts that spawn shells) and nvm's start-up is noticeable, especially in zsh
- You switch Node.js versions per project with .nvmrc or .node-version files and want it to happen on cd

## Skip it when

- You work in a few long-lived shells: the gap is milliseconds per shell or switch, and the node you run is the same binary either way
- You need nvm-specific behaviour or scripts that call nvm's shell functions directly

## How it is fast

nvm is several thousand lines of shell functions that zsh or bash must parse and run on every new shell and every nvm use. fnm is a native binary: fnm env prints a few environment variables, and switching versions points a per-shell symlink directory at an already-unpacked Node.js install, so the shell runs one short process instead of interpreting a large script.

## What it costs

- GPL-3.0 licensed binary
- The --use-on-cd hook runs fnm on every directory change

## Problems with the evidence

- The ~40x in fnm's launch post is from 2019, a ten-run test on the author's MacBook, of a version written in Reason/OCaml before the Rust rewrite
- The 2025 run's bash start-up test passes --rcfile to a non-interactive bash -c, which never reads it, so its bash start-up rows (2 ms, 0 ms overhead for every manager) measure nothing; the zsh rows are the ones that load the managers
- The 2025 article's headline 500x is Volta against nvm, not fnm, and the fnm and nvm versions were not recorded
- pnpm's benchmark is run by a competing Node.js version switcher, measures the best of 10 runs for running node and a single run for installs, and found fnm slower than nvm at installing Node.js
- Only the manager's overhead is measured; Node.js itself runs at the same speed whichever manager selected it

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Fast and simple Node.js version manager, built in Rust
>
> — [github.com/Schniz/fnm/blob/07f13237ae208f531f8ea88d4cfde3160c22f99a…](https://github.com/Schniz/fnm/blob/07f13237ae208f531f8ea88d4cfde3160c22f99a/README.md)

> fnm is a very fast Node.js version manager, ~40x faster than NVM.
>
> — [dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j](https://dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j)

> I ran it 10 times for each binary, and the results were amazing: NVM’s test case was around 600ms on my machine fnm’s test case was around 15ms on my machine
>
> — [dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j](https://dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j)

> fnm: Fast and Simple Node.js Version Manager # commandline # reason # javascript # ocaml
>
> — [dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j](https://dev.to/schniz/fnm-fast-and-simple-node-js-version-manager-189j)

> | Benchmark Type | Shell | Mode | nvm (ms) | fnm (ms) | volta (ms) | Best Performer |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> | **Version Switch** | bash | cold | 288 | 11 | 3 | volta (96.0x faster than nvm) | | **Version Switch** | bash | warm | 148 | 4 | 3 | volta (49.3x faster than nvm) | | **Version Switch** | zsh | cold | 508 | 10 | 1 | volta (508.0x faster than nvm) | | **Version Switch** | zsh | warm | 217 | 5 | 2 | volta (108.5x faster than nvm) |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> | **Shell Startup** | zsh | cold | 543 (542ms overhead) | 11 (10ms overhead) | 4 (3ms overhead) | volta (180.6x faster than nvm) |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> | **Workflow** | bash | warm | 1922 | 192 | 193 | fnm (10.0x faster than nvm) | | **Workflow** | zsh | cold | 4215 | 261 | 197 | volta (21.3x faster than nvm) |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> fnm is 26.1x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> fnm is 37.0x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> fnm is 50.8x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> fnm is 43.4x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> fnm is 16.1x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> **Generated:** July 3, 2025   **System:** macOS Darwin 24.5.0   **Node.js Versions Tested:** 18.17.0, 20.10.0, 24.3.0
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> if hyperfine --warmup 5 --runs 25 --export-json "/tmp/${manager}_zsh_cold.json" "$cmd1" "$cmd2" "$cmd3"
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/version-switch/zsh-cold.sh)

> "bash --rcfile '$nvm_rc' -c exit"
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/shell-startup/bash-cold.sh)

> MacBook Pro 16" M3 Max with 48GB RAM
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> bash 3.2.57, zsh 5.9 with oh-my-zsh
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> "fnm": { "version": "1.39.0", "results": { "cleanInstall": 2395.34, "warmStoreInstall": 2478.31, "runInProject": 3.97 } }, "nvm": { "version": "0.41.0", "results": { "cleanInstall": 1835.71, "warmStoreInstall": 1536.47, "runInProject": 45.06 } }
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarks.json)

> runInProject: 'fnm exec -- node --version',
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarkNodeVersions.js)

> runInProject: 'nvm use --silent && node --version',
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/benchmarkNodeVersions.js)

> runs-on: ubuntu-latest
>
> — [github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a02…](https://github.com/pnpm/benchmarks/blob/7b094908b542988094876f59ef2b27a9a020a25f/.github/workflows/benchmark.yml)

</details>
