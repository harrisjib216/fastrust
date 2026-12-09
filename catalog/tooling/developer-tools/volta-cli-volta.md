# Volta (JavaScript tool manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🔴 abandoned

> Unmaintained Rust Node.js tool manager; the 500x over nvm is from a test that never runs node, and with node run through its shims it is 10x-21x, level with fnm.

| | |
|---|---|
| **Beats** | nvm (the Bash Node.js version manager, sourced from the shell's rc file), for shell start-up, switching Node.js versions and running node across projects pinned to different versions |
| **Claimed result** | Volta README: Volta is built in Rust and ships as a snappy static binary (no numbers). Independent run (M3 Max, macOS), nvm vs Volta: zsh cold load-and-switch 508 vs 1 ms (volta is 508.0x faster than nvm); article: up to a 500x performance difference, NVM taking up to 508ms to initialize in a fresh Zsh shell, while Volta manages the same in 1ms. Workflow test that runs node through Volta's shims: zsh cold 4215 vs 197 ms (21.3x), bash cold 2487 vs 201 ms (12.3x), bash warm 1922 vs 193 ms (volta is 9.9x faster than nvm), with fnm at 261, 241 and 192 ms |
| **Workload** | A fresh zsh or bash process that loads the version manager and selects one of Node 18.17.0, 20.10.0 or 24.3.0 (hyperfine, 5 warm-ups, 25 runs per version; for Volta, adding its bin directory to PATH, changing into a project pinned in package.json and running which node), zsh start-up with the manager's init in an rc file, and a scripted workflow of opening shells, changing between three projects pinned to different versions and running node scripts |
| **Metric** | wall time (ms, lower is better) |
| **Hardware** | MacBook Pro 16-inch, M3 Max, 48 GB RAM |
| **OS** | macOS 15.5 (Darwin 24.5.0), bash 3.2.57 and zsh 5.9 with oh-my-zsh |
| **Toolchain** | Volta and nvm versions not recorded (Volta 2.0.2 was current); Node.js 18.17.0, 20.10.0 and 24.3.0 |
| **Measured** | 2025-07-03 |
| **Last commit** | 2025-11-15 |
| **Platforms** | Linux, macOS and Windows; any shell |
| **Install** | curl https://get.volta.sh \| bash, or the Windows installer |
| **Links** | [repository](https://github.com/volta-cli/volta) · [documentation](https://docs.volta.sh/) · [benchmark](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md) |

## Verdict

Volta's README calls it fast and snappy but publishes no numbers. The one measurement against nvm, an independent July 2025 hyperfine run on an M3 Max, is the source of the widely repeated 500x: 508 ms for nvm against 1 ms for Volta to load and switch in a fresh zsh. Volta's side of that test only puts its shim directory on PATH and runs which node, so it never runs node through Volta's shim, which is where Volta pays its cost. In the same suite's workflow test, which does run node through the shims, Volta was 9.9x to 21.3x faster than nvm and level with fnm. Volta has also been unmaintained since 2025, and its README recommends mise.

**Why tier B:** Independent of Volta's authors, with the hyperfine scripts public and the machine, OS, shells and Node versions stated; the Volta and nvm versions are not recorded.

## Use it when

- You already use Volta and it works: the README says it should keep working, and its per-call shim overhead is small next to nvm's start-up
- Shell start-up time with nvm under zsh is the problem you are solving, and you can live with an unmaintained tool for now

## Skip it when

- Starting fresh: Volta is unmaintained and its maintainers recommend mise; fnm measured about the same in the workflow test
- You expect the 500x: that compares nvm loading and switching with a which node lookup

## How it is fast

Volta puts shims for node, npm and other tools on PATH once, so a new shell sources nothing; each call to node runs Volta's native shim, which reads the project's package.json pin and execs the right binary. nvm instead parses thousands of lines of shell functions on every new shell and on every nvm use.

## What it costs

- Every invocation of a managed tool goes through Volta's shim instead of running the binary directly
- No further fixes or releases

## Problems with the evidence

- The 508x and 500x figures come from the version-switch test, whose Volta command only sets PATH, changes directory and runs which node; Volta's shim, which resolves the version on every node call, is not exercised there
- The workflow test runs node through Volta's shims and is the fairer comparison: 9.9x to 21.3x faster than nvm, and within a few milliseconds of fnm
- One machine (an M3 Max), one run of the suite, versions of Volta and nvm not recorded
- Volta's own pages make no quantified claim; there is no first-party benchmark to check
- Volta is unmaintained: the maintainers say they will not fix breakages from new OS releases

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Install and run any JS tool quickly and seamlessly! Volta is built in Rust and ships as a snappy static binary.
>
> — [github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79…](https://github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79435a5/README.md)

> **Volta is unmaintained.**
>
> — [github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79…](https://github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79435a5/README.md)

> We recommend migrating to [`mise`](https://mise.jdx.dev/).
>
> — [github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79…](https://github.com/volta-cli/volta/blob/5eedd5fb2f682baceb47a242289111fcd79435a5/README.md)

> Our benchmarks show NVM taking up to 508ms to initialize in a fresh Zsh shell, while Volta manages the same in 1ms.
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> The benchmarks don't lie: there's up to a 500x performance difference between Node.js version managers.
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> MacBook Pro 16" M3 Max with 48GB RAM
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> bash 3.2.57, zsh 5.9 with oh-my-zsh
>
> — [nodevibe.substack.com/p/the-500x-performance-gap-between](https://nodevibe.substack.com/p/the-500x-performance-gap-between)

> | Benchmark Type | Shell | Mode | nvm (ms) | fnm (ms) | volta (ms) | Best Performer |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> | **Version Switch** | zsh | cold | 508 | 10 | 1 | volta (508.0x faster than nvm) |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> | **Workflow** | bash | cold | 2487 | 241 | 201 | volta (12.3x faster than nvm) | | **Workflow** | bash | warm | 1922 | 192 | 193 | fnm (10.0x faster than nvm) | | **Workflow** | zsh | cold | 4215 | 261 | 197 | volta (21.3x faster than nvm) |
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> volta is 9.9x faster than nvm
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> **Generated:** July 3, 2025   **System:** macOS Darwin 24.5.0   **Node.js Versions Tested:** 18.17.0, 20.10.0, 24.3.0
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/BENCHMARK_RESULTS.md)

> cmd1="zsh -c 'export VOLTA_HOME=\"\$HOME/.volta\" && export PATH=\"\$VOLTA_HOME/bin:\$PATH\" && cd /tmp/volta-test-v1 && which node > /dev/null'"
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/version-switch/zsh-cold.sh)

> cd $PROJECTS_DIR/proj-a && node $PROJECTS_DIR/test-script.js >/dev/null
>
> — [github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/…](https://github.com/pavel-romanov8/node-js-version-managers-benchmarks/blob/9023e955470b78fde874c762573cdb1fd933ff1b/workflow/zsh-cold.sh)

</details>
