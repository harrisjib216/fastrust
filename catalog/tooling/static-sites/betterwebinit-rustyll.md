# Rustyll (Jekyll-compatible static site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> Jekyll-compatible static site generator in Rust whose '10-100x faster than Jekyll' table has no method, hardware or benchmark code behind it.

| | |
|---|---|
| **Beats** | Jekyll (Ruby), version not stated; Hugo and Eleventy also listed |
| **Claimed result** | README: Sites build 10-100x faster than with Ruby-based Jekyll; 1000 pages: Rustyll 0.8s and 45 MB, Jekyll 25.3s and 320 MB, Hugo 1.2s, Eleventy 8.5s. For comparison, the seite harness (Apple M4 Pro, 2026) measured 1,000 minimal pages at 484 ms for Jekyll and 148 ms for Hugo |
| **Workload** | 'A site with 1000 pages', otherwise undescribed |
| **Metric** | Build time and memory |
| **Last commit** | 2025-12-26 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo install rustyll |
| **Links** | [repository](https://github.com/betterwebinit/rustyll) · [benchmark](https://github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e4030b43695cd6/README.md) |

## Verdict

The README says sites build 10-100x faster than with Jekyll and shows a 1,000-page table (Rustyll 0.8s, Jekyll 25.3s, Hugo 1.2s), but gives no hardware, versions, site content or code, and the same README lists a performance benchmarking suite as not yet built. The table's figures are also out of line with a public 2026 harness, where Jekyll 4.4.1 built 1,000 minimal pages in 484 ms and Hugo in 148 ms; the claim cannot be checked.

**Why tier D:** First-party table with no method, hardware, versions or benchmark code; the repository's roadmap marks the benchmarking suite as unfinished.

## Skip it when

- You want a faster Jekyll replacement backed by measurements: the published table cannot be reproduced
- You need proven Jekyll compatibility: the README promises it 'with minimal changes', and the v0.8.0 release notes list failing tests

## How it is fast

Rustyll reimplements Jekyll's pipeline (front matter, Liquid templates, Markdown, collections, pagination) in compiled Rust, which removes Ruby interpreter start-up and per-object overhead. How much that saves on a real Jekyll site has not been published in a form anyone can check.

## What it costs

- AGPL-3.0
- Compatibility with Jekyll themes and plugins is partial

## Problems with the evidence

- No hardware, versions, content or harness given for the table; the README's roadmap lists 'Performance benchmarking suite' as unchecked
- The Jekyll figure (25.3 s for 1,000 pages) is about 50x what an independent 2026 harness measured for Jekyll 4.4.1 on 1,000 minimal pages; content differences could explain part of that, but nothing is stated
- The README links to a different GitHub organization (better-web-initiative) than the repository's

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> - **Dramatically faster builds** - Sites build 10-100x faster than with Ruby-based Jekyll
>
> — [github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e40…](https://github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e4030b43695cd6/README.md)

> Here are some comparisons with other static site generators (building a site with 1000 pages):
>
> — [github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e40…](https://github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e4030b43695cd6/README.md)

> | Rustyll       | 0.8s       | 45 MB        | | Jekyll        | 25.3s      | 320 MB       | | Hugo          | 1.2s       | 65 MB        | | Eleventy      | 8.5s       | 180 MB       |
>
> — [github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e40…](https://github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e4030b43695cd6/README.md)

> - [ ] Performance benchmarking suite
>
> — [github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e40…](https://github.com/betterwebinit/rustyll/blob/eb388f33816311b3d7df09fe52e4030b43695cd6/README.md)

> | hugo | 148 ms | 148 ms ± 2 ms | 145 ms | 151 ms | 134 MiB | 1.79× | 1.79× |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | jekyll | 484 ms | 485 ms ± 4 ms | 483 ms | 493 ms | 71 MiB | 5.85× | 5.85× |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> Measured 2026-11-05 on one machine.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | Machine | Apple M4 Pro (14 cores), 48 GB RAM |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

</details>
