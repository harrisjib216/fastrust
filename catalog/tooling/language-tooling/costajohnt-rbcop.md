# rbcop (RuboCop 1.92.2 reimplemented in Rust, against rubocop --parallel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> RuboCop 1.92.2 rebuilt in Rust on Prism, with byte-identical output, that linted rails and brew 20x-25x faster than rubocop --parallel, but only 2.4x-6.4x where a config needs cops it has not ported.

| | |
|---|---|
| **Beats** | RuboCop 1.92.2 (Ruby 4.0.6) run with --parallel and an empty result cache, as in a CI job without a restored cache |
| **Claimed result** | 4 vCPUs, wall seconds, median of 3, rubocop --parallel vs rbcop: rails (3,476 files) 51.2 s vs 2.02 s (25x); brew 71.1 s vs 3.51 s (20x); mastodon 61.8 s vs 9.73 s (6.4x; 3.91 s, 16x with RBCOP_FALLBACK=0); discourse (12,441 files) 142.4 s vs 48.67 s (2.9x; 6.80 s, 21x); fastlane 30.6 s vs 12.93 s (2.4x). Warm RuboCop cache on rails: 2.1 s |
| **Workload** | Linting rails, discourse, mastodon, brew (Library/Homebrew), solidus and fastlane with each project's own .rubocop.yml and plugins, cold result cache |
| **Metric** | wall time (median of 3 runs), at 2 and 4 pinned vCPUs |
| **Hardware** | Linux container on an Intel Core i9-8950HK host (6 cores / 12 threads), pinned to 2 or 4 vCPUs (hyperthread pairs) |
| **OS** | Debian 13.7, kernel 7.0.14-30-pve |
| **Toolchain** | rbcop release build of commit e2804db7 (rust-toolchain 1.97.0); Ruby 4.0.6, RuboCop 1.92.2 with pinned plugin versions |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for macOS arm64/x86_64 and Linux x86_64/aarch64 (glibc 2.17+ and musl), shipped in a gem, a GitHub Action and Homebrew |
| **Install** | gem "rbcop", require: false (then bundle exec rbcop); or brew install costajohnt/tap/rbcop |
| **Links** | [repository](https://github.com/costajohnt/rbcop) · [documentation](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/migration.md) · [benchmark](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/benchmarks.md) |

## Verdict

In a careful CI-shaped benchmark against RuboCop's own parallel mode on six real codebases, with identical offenses checked before timing, rbcop was 20x-25x faster on rails and brew, where it implements every enabled cop, but only 2.4x-6.4x on discourse, mastodon, solidus and fastlane, where cops it lacks run in a RuboCop child; skipping those (RBCOP_FALLBACK=0) gave 16x-21x. A warm RuboCop cache on an unchanged tree closes most of the gap.

**Why tier A:** First-party, but the benchmark script, raw TSVs, pinned commits, Ruby and plugin versions, CPU pinning, container and host CPU, load monitoring and output-equality checks are all published.

## Use it when

- CI runs RuboCop without a restored result cache, and your enabled cops are all among the ones rbcop implements
- You lint large Ruby monorepos and want RuboCop's exact output and configuration

## Skip it when

- Your config relies on custom or plugin cops rbcop does not implement: the RuboCop fallback child takes most of the time
- You lint locally on an unchanged tree with RuboCop's warm cache, which took 2.1 s on rails

## How it is fast

A native binary parses with Prism and runs all of RuboCop's 613 core cops (and those of the main plugins) in one pass per file across threads, without Ruby's interpreter start-up, gem loading and per-process cop setup; RuboCop --parallel forks worker processes that each build their own cop teams. Unported plugin or custom cops are handed to a RuboCop child process, which then dominates the run.

## What it costs

- Not on crates.io; built against a patched vendored ruby-prism
- --require/--plugin Ruby code and custom formatters hand the whole run to RuboCop

## Problems with the evidence

- Measured in a container on a 2018 laptop CPU, not on a hosted CI runner; the document says ratios are likely but not verified to carry over
- The 2- and 4-vCPU shapes assume hyperthread-paired vCPUs; on separate cores RuboCop --parallel gains more
- Pre-1.0 (0.4.0) and tied to RuboCop 1.92.2

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | rails | 3,476 | 51.2 s | 2.02 s | 25x | | | | discourse | 12,441 | 142.4 s | 48.67 s | 2.9x | 6.80 s | 21x | | mastodon | 3,297 | 61.8 s | 9.73 s | 6.4x | 3.91 s | 16x | | brew | 1,977 | 71.1 s | 3.51 s | 20x | | | | solidus | 2,171 | 28.5 s | 9.78 s | 2.9x | 1.53 s | 19x | | fastlane | 1,355 | 30.6 s | 12.93 s | 2.4x | 1.57 s | 19x |
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/README.md)

> CI-shaped runs (Linux container, 4 vCPUs, each project's own config, RuboCop 1.92.2 with an empty result cache, median of 3): rbcop is 20x to 25x faster than `rubocop --parallel` where it implements every enabled cop (rails, brew).
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/README.md)

> - Machine: CT 440, a Linux container on an Intel Core i9-8950HK host (6 cores / 12 threads; the   container sees CPUs 0-9), Debian 13.7, kernel 7.0.14-30-pve, x86_64. Ruby 4.0.6 with   RuboCop 1.92.2
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/benchmarks.md)

> took 2.1 s (rails), 6.8 s (discourse), 3.5 s (mastodon), 5.5 s (brew), 2.7 s (solidus) and 2.1 s (fastlane) at 4 vCPUs.
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/benchmarks.md)

> Output was compared before timing: each corpus linted once by RuboCop, by rbcop and by rbcop   with `RBCOP_FALLBACK=0`, with the same config (`--format emacs`). Offenses were identical in all   three
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/benchmarks.md)

> This is not a GitHub runner. It is a container on a 2018 laptop CPU; hosted runners use other   (server) CPUs, so absolute times there will differ. The ratios are more likely to carry over,   but that is not verified.
>
> — [github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab…](https://github.com/costajohnt/rbcop/blob/3621db8960ea2120c15d6eb45596424dab58b66d/docs/benchmarks.md)

</details>
