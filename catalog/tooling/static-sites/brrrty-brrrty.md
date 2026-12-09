# Brrrty (Eleventy-compatible static site generator, against 11ty)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of Eleventy that builds existing 11ty sites byte-for-byte identically about 2.6x-3.5x faster, including on CI runners.

| | |
|---|---|
| **Beats** | Eleventy (11ty) 3.1.8 on Node.js, building the same site from the same templates |
| **Claimed result** | Clean build of a 2,272-file blog: Apple M4 MacBook Pro Brrrty 0.85 s vs 11ty 3.1.8 2.32 s (2.7 times); GitLab shared runner 1.47 s vs 3.82 s (2.6 times); GitHub Actions runner 1.87 s vs 4.80 s (2.6 times). Synthetic 1,000-post blog (sample output, Brrrty 0.0.11): mean 2.89 s vs 0.86 s, 3.4x |
| **Workload** | Clean builds (output folder deleted) of an 11ty blog with Liquid and Nunjucks layouts, Markdown with syntax highlighting, paginated tag pages, an Atom feed and passthrough images |
| **Metric** | wall-clock time per full build, process start to exit (mean of 5 after a warm-up in the synthetic benchmark) |
| **Hardware** | Apple M4 MacBook Pro; GitLab shared runner; GitHub Actions runner (4 CPUs) |
| **Toolchain** | Brrrty release build; Node 24 with 11ty 3.1.8, eleventy-plugin-rss 3.1.0, eleventy-plugin-syntaxhighlight 5.0.2 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for macOS (arm64, x64) and Linux (arm64, x64, static); cargo install anywhere Rust 1.89+ runs |
| **Install** | npx brrrty init (then npm install), or cargo install brrrty |
| **Links** | [repository](https://github.com/brrrty/brrrty) · [documentation](https://brrrty.com/) · [benchmark](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md) |

## Verdict

Clean builds of a real 2,272-file blog were 2.6x-2.7x faster than 11ty 3.1.8 (0.85 s vs 2.32 s on an Apple M4 MacBook Pro, 1.47 s vs 3.82 s on a GitLab shared runner, 1.87 s vs 4.80 s on a GitHub runner) with every output file byte-identical. The repository's reproducible synthetic-blog benchmark, which fails on any differing file, shows 3.4x in its sample output. Modest but honest numbers that include both tools' startup.

**Why tier C:** First-party; the synthetic benchmark (generator, site, runner script, GitHub workflow) is public and checks byte-identical output, but the headline figures are from a blog whose source is not in the repository, on loosely described machines, with no rustc version.

## Use it when

- An existing 11ty site with many pages whose build time matters in CI or local previews
- You want to keep 11ty's templates and output while dropping most of the Node toolchain

## Skip it when

- Your eleventy.config.js relies on JavaScript plugins or code Brrrty cannot port (they become TODOs and block the build)
- Small sites, where builds already take a second or two either way

## How it is fast

A native binary renders Liquid and Nunjucks templates and Markdown without starting Node and loading 11ty's JavaScript, and builds pages in parallel across cores; the config is a small Rhai script instead of JavaScript.

## What it costs

- The config must be ported to Rhai; brrrty init does most of it and marks what it cannot port with TODOs that block the build
- A young reimplementation that has to track 11ty's behaviour release by release

## Problems with the evidence

- The 3.4x synthetic-benchmark table is a sample from an old version (0.0.11); rerun it for current numbers
- Gains on 4-CPU runners are similar to a laptop here, but the README warns they depend on core count
- Early project (0.x); the authors recommend brrrty doctor --verify on a copy of your site

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Clean build of a 2,272-file blog. MacBook Pro, Apple M4: Brrrty 0.85 s, 11ty 3.1.8 2.32 s, 2.7 times faster. GitLab shared runner: 1.47 s vs 3.82 s, 2.6 times. GitHub Actions runner: 1.87 s vs 4.80 s, 2.6 times. Every output file is byte-identical to 11ty's.
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/README.md)

> | | 11ty 3.1.8 | Brrrty 0.0.11 | |---|---:|---:| | mean | 2.89 s | 0.86 s | | min | 2.83 s | 0.81 s | | speedup (mean) | | 3.4x |
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md)

> Each run builds the blog with both tools, times them, and checks that Brrrty's output is byte-compatible with 11ty's: every file is compared, and any file that differs, is missing or is extra fails the run.
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md)

> Timings depend on the machine: a GitHub runner has 4 CPUs, and Brrrty builds pages in parallel, so expect a different speedup than on a laptop.
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md)

> Brrrty is the binary just built from this checkout, and 11ty comes from `site/package-lock.json` (11ty 3.1.8, feed plugin 3.1.0, highlighting plugin 5.0.2).
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md)

> 1,000 Markdown posts over about 11 years
>
> — [github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35…](https://github.com/brrrty/brrrty/blob/915d3a1646c03a3544c34f387b954d973fd35100/bench/README.md)

</details>
