# shirobai (Rust implementations of RuboCop cops)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Swaps 108 RuboCop cops (and 37 plugin cops) for byte-compatible Rust versions, cutting real rubocop runs on Rails codebases by about a third; slower on configs that disable most cops.

| | |
|---|---|
| **Beats** | Stock RuboCop 1.91.0 (with rubocop-rails 2.37.0 and rubocop-performance 1.27.0) run through its own CLI on each project's .rubocop.yml |
| **Claimed result** | Real CLI, median of 5 rounds on a 4-vCPU ubuntu-latest runner: Mastodon 109.97s stock vs 74.36s (-32.4%) core only, 63.87s (-41.9%) with plugin gems; Discourse 179.37s vs 121.38s (-32.3%) / 113.59s (-36.7%); Redmine 54.56s vs 37.21s (-31.8%) / 35.74s (-34.5%); fluentd 5.75s vs 6.07s (+5.5%) / 6.27s (+9.0%) |
| **Workload** | Linting whole codebases (Mastodon 3,206 files, Discourse 10,229, Redmine 1,058, fluentd 456) with each project's own RuboCop configuration and plugins |
| **Metric** | wall-clock time of the rubocop CLI (median of 5 rounds) |
| **Hardware** | GitHub Actions ubuntu-latest, 4-vCPU shared runner |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest) |
| **Toolchain** | Ruby 4.0 in the bench workflow; Rust 1.100.1 pinned in rust-toolchain.toml; RuboCop 1.91.0, rubocop-rails 2.37.0, rubocop-performance 1.27.0; shirobai at commit 2ba4154 |
| **Measured** | 2026-10-10 |
| **Last commit** | 2026-12-04 |
| **Platforms** | CRuby 3.1+ with RuboCop, via rb_sys (precompiled or built from source) |
| **Install** | Add gem "shirobai" (and optionally shirobai-rspec, shirobai-rails, shirobai-performance) next to rubocop in the Gemfile |
| **Links** | [repository](https://github.com/takayamaki/shirobai) · [documentation](https://rubygems.org/gems/shirobai) · [benchmark](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md) |

## Verdict

On three large Rails codebases the real rubocop CLI ran 32% to 42% faster with shirobai's Rust cops in place (Mastodon 109.97 s to 63.87 s, Discourse 179.37 s to 113.59 s, Redmine 54.56 s to 35.74 s), after checking that both report the same offenses. The project also publishes the case where it loses: on fluentd, whose config disables most default cops, it was 5.5% to 9% slower.

**Why tier A:** First-party, but the benchmark is a checked-in GitHub Actions workflow on public corpora, with the runner type, RuboCop and plugin versions, the pinned Rust toolchain and the measured commit stated; each run verifies identical offense sets first.

## Use it when

- RuboCop takes minutes in CI or pre-commit on a large Ruby or Rails codebase with mostly default cops enabled
- You want speed without leaving RuboCop's config, plugins and custom cops

## Skip it when

- Your config disables most default cops: on fluentd the extension's load cost exceeded the saving
- You cannot accept an experimental gem in the lint path; the author makes no production guarantee

## How it is fast

RuboCop stays in charge of configuration, reporting and autocorrect, but the replaced cops do their AST walks and checks in Rust through one native extension instead of running Ruby node-pattern matching and callbacks for every node.

## What it costs

- A native extension in the linter, which must track each RuboCop release's cop behavior
- A fixed load cost that small or restricted configurations don't win back

## Problems with the evidence

- First-party benchmark on shared CI runners
- Results depend on how much of the time a codebase spends in the replaced cops; the authors say to measure first
- Experimental: compatibility is verified against stock cop specs and the four corpora, not guaranteed

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **Real-world speedup** — real CLI, each project's own `.rubocop.yml`,   all plugin gems installed, median of 5 rounds:
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> | Mastodon | 3,206 | 14 | 109.97s | 74.36s (-32.4%) | 63.87s (**-41.9%**) |   | Discourse | 10,229 | 25 | 179.37s | 121.38s (-32.3%) | 113.59s (**-36.7%**) |   | Redmine | 1,058 | 10 | 54.56s | 37.21s (-31.8%) | 35.74s (**-34.5%**) |   | fluentd | 456 | 0 | 5.75s | 6.07s (+5.5%) | 6.27s (+9.0%) |
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> Measured on GitHub Actions `ubuntu-latest` (4-vCPU shared runner)   against shirobai at commit [`2ba4154`](https://github.com/takayamaki/shirobai/commit/2ba4154)   (RuboCop 1.91.0 / rubocop-rails 2.37.0 / rubocop-performance 1.27.0).
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> Each run first verifies that stock and shirobai report the **same offense set**   on the corpus's own config; the table shows the median time to lint the same code.
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> fluentd is the honest fine print: its config disables most default cops,   so there is little for shirobai to replace and the fixed cost of loading   the native extension slightly exceeds the saving
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> - **108 cops** reimplemented in Rust (Lint / Layout / Metrics / Naming / Style).
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/README.md)

> ruby-version: "4.0"
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/.github/workflows/bench.yml)

> channel = "1.100.1"
>
> — [github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142…](https://github.com/takayamaki/shirobai/blob/b5794c137e015debe9e704fa289c142e9c5dd656/rust-toolchain.toml)

</details>
