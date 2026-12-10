# Zensical (successor to Material for MkDocs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust and Python` · `MIT` · 🟢 active

> Rust-and-Python successor to Material for MkDocs claiming 4-5x faster rebuilds; its makers say first builds can be slower than MkDocs, and publish no timings.

| | |
|---|---|
| **Beats** | MkDocs with the Material for MkDocs theme (Python) |
| **Claimed result** | Launch post (November 5, 2025): 5x faster rebuilds; the initial build can sometimes be slower than with MkDocs, repeated builds are already 4 to 5x faster. Roadmap: an experimental Rust parser more than 50x faster than Python Markdown (not shipped) |
| **Workload** | Rebuilding a Material for MkDocs-compatible documentation site, especially while serving it with live reload; the sites measured are not described |
| **Metric** | Rebuild time |
| **Measured** | 2025-11-05 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python package with native wheels for Linux, macOS and Windows; Docker image |
| **Install** | pip install zensical (or uv add zensical) |
| **Links** | [repository](https://github.com/zensical/zensical) · [documentation](https://zensical.org/docs/get-started/) · [benchmark](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/) |

## Verdict

The launch post headlines '5x faster rebuilds' but in the same breath says the initial build can sometimes be slower than with MkDocs; only repeated builds, where its differential engine skips unchanged files, are 4 to 5x faster. No site, size, hardware or timings are given, and Markdown still goes through Python Markdown, so the Rust core speeds up incremental work rather than full builds. The roadmap's 50x Markdown parser is experimental and unreleased.

**Why tier D:** First-party, directional figures with no published measurements, sites, hardware or harness.

## Use it when

- You maintain a Material for MkDocs site and spend time waiting on rebuilds while editing: incremental rebuilds are where the claimed gain is
- You are planning a move off MkDocs anyway, since Material for MkDocs is in maintenance mode

## Skip it when

- CI build time of a full, cold build is the problem: the makers say it can be slower than MkDocs
- You depend on MkDocs plugins that Zensical does not yet replace

## How it is fast

Zensical runs on ZRX, a Rust differential build engine that tracks which inputs changed and rebuilds only the pages that depend on them, so an edit while serving the site re-renders a few pages instead of the whole site as MkDocs does. Markdown is still rendered by Python Markdown, with marshalling between Rust and Python, which is why full builds are not faster; a Rust Markdown parser is in development.

## What it costs

- Not yet at feature parity with Material for MkDocs; some MkDocs plugins have no Zensical equivalent
- Native extension in the Python package instead of pure Python

## Problems with the evidence

- No numbers beyond '5x' and '4 to 5x', and no description of the sites, their size or the machine
- The post is from the November 2025 launch; the page notes that plans have since changed, and no newer timings are published
- The 50x Markdown parser figure is for an experimental component not in any release
- The only outside timing found is anecdotal: on 30 May 2026 the Gadgetbridge website maintainers measured a clean zensical build of their migration branch at 63 s against 6.51 s for mkdocs build on main (about 10x slower), cause unknown, with no machine or versions given and the two branches not identical; it says nothing about the incremental rebuilds the 5x claim is about.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> November 5, 2025
>
> — [squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

> 5x faster rebuilds
>
> — [squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

> Markdown rendering needs to go through Python Markdown, which forces us to pay for extra marshalling costs.
>
> — [squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

> While the initial build can sometimes be slower than with MkDocs, repeated builds – especially when serving the site – are already 4 to 5x faster, as only changed files need to be rebuilt.
>
> — [squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

> ZRX , our new differential build engine, creates a solid foundation for Zensical
>
> — [squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

> We're experimenting with an extensible Rust parser compatible with Python Markdown.
>
> — [zensical.org/roadmap/](https://zensical.org/roadmap/)

> Our latest parser benchmarks show it running more than 50x faster than Python Markdown.
>
> — [zensical.org/roadmap/](https://zensical.org/roadmap/)

> Zensical is written in Rust and Python, and is published as a Python package .
>
> — [zensical.org/docs/get-started/](https://zensical.org/docs/get-started/)

> joserebelo commented 2026-05-30 00:50:07 +02:00 Author Owner Copy link Copy Markdown I can confirm the massive build time difference: uv run zensical build on your branch - 63s uv run mkdocs build on main - 6.51s Both clean builds. Unclear why.
>
> — [codeberg.org/Freeyourgadget/website/issues/205](https://codeberg.org/Freeyourgadget/website/issues/205)

> It does not yet look to offer feature parity with Material for MkDocs , namely for the plugins (blog, macros, rss, redirects, social cards), so we are likely not in a rush to migrate yet.
>
> — [codeberg.org/Freeyourgadget/website/issues/205](https://codeberg.org/Freeyourgadget/website/issues/205)

</details>
