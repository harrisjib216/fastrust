# Palya (static site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · ⚪ unknown

> A minimal Rust static site generator that builds a 7,500-post site 1.40x faster than Hugo once Hugo's extra feeds are disabled.

| | |
|---|---|
| **Beats** | Hugo v0.154.4+extended with RSS, sitemap and robots.txt output disabled so both tools render the same post, section and tag pages |
| **Claimed result** | Cold build of 7500 Markdown posts, hyperfine 1 warm-up + 10 runs: Palya 2.134 s ± 0.065 s vs Hugo 2.986 s ± 0.038 s ('palya ran 1.40 ± 0.05 times faster than hugo'); CPU (user) time 8.893s vs 13.692s. An earlier run before disabling Hugo's RSS and sitemaps showed 1.92x. Incremental rebuild of one changed file at that scale: ~2 seconds down to ~400ms (Palya only) |
| **Workload** | Full cold build (output directory deleted before each run) of a generated site: 7,500 Markdown posts across three collections with two tags each and code blocks, rendered through Jinja-style templates; 7,520 HTML files from Palya and 7,527 from Hugo |
| **Metric** | wall time per full build (hyperfine mean) |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS (Darwin 25.1.0) |
| **Toolchain** | Palya 0.4.0 (Rust 2024 edition, build flags not stated); Hugo v0.154.4+extended |
| **Measured** | 2026-04-19 |
| **Last commit** | 2026-04-19 |
| **Platforms** | Single binary from GitHub releases; builds from source with cargo |
| **Install** | Download the binary from the GitHub releases page (not published on crates.io) |
| **Links** | [repository](https://github.com/anirudh-os/palya) · [documentation](https://github.com/anirudh-os/palya#readme) · [benchmark](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/) |

## Verdict

On a seeded 7,500-post corpus, cold builds took 2.134 s with Palya 0.4.0 against 2.986 s with Hugo, 1.40x faster, and used 8.893 s of CPU time against Hugo's 13.692 s. The author reports that a first run showed 1.92x until Hugo's extra RSS and sitemap output was switched off, and that Hugo does more work per page; the remaining margin is modest and from one machine.

**Why tier C:** First-party blog post with a committed, seeded corpus generator and hyperfine script, so the run is reproducible; the hardware is only 'Apple M-series' and no Rust toolchain or build flags are given.

## Use it when

- A Markdown blog or notes site with Jinja-style templates where a single binary and parallel builds are enough
- You want incremental rebuilds that skip unchanged files

## Skip it when

- You need Hugo's or Zola's themes, shortcodes, image processing, i18n or asset pipeline
- A few hundred pages, where both tools finish in well under a second

## How it is fast

Content files are parsed with pulldown-cmark and rendered with MiniJinja in parallel through rayon's par_iter, with syntect highlighting at build time; a BLAKE3 hash cache skips unchanged files on rebuilds. It also does less per page than Hugo, which the author offsets only by disabling RSS, sitemap and robots output.

## What it costs

- Small feature set: no RSS, sitemap, image pipeline or themes
- Not on crates.io; one release so far

## Problems with the evidence

- First-party, single machine; the 1.40x margin is modest and was 1.92x before the author made the comparison fair
- Hugo does more work per file because it supports many more features, as the post itself notes
- Hugo was not given an incremental comparison; the ~400ms rebuild figure is Palya-only
- The post is dated 19/04/2025 but cites Hugo v0.154.4 and the repository's benchmark commit is from 2026-04-19

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Time (mean ± σ) : 2.134 s ± 0.065 s
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> Time (mean ± σ) : 2.986 s ± 0.038 s
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> palya ran 1.40 ± 0.05 times faster than hugo
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> Hardware: Apple M-series, macOS Darwin 25.1.0. Hugo v0.154.4+extended, Palya 0.4.0.
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> It generates 7500 Markdown posts distributed across three content collections
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> Hugo’s hugo.toml has disableKinds = ["RSS", "sitemap", "robotsTXT"] set
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> my first run of this benchmark before fixing the methodology showed 1.92x
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> Palya uses 8.893s of CPU across all cores for a 2.134s wall clock. Hugo uses 13.692s of CPU for 2.986s.
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> Results were verified: Palya produced 7520 HTML files, Hugo produced 7527
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> drops the rebuild time of a single modified file from ~2 seconds down to ~400ms
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> hugo does more work per file due all those features it supports
>
> — [shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/](https://shadow-erc.pages.dev/blog/i-built-a-ssg-in-rust-that-beat-hugo/)

> hyperfine --warmup 1 --runs 10
>
> — [github.com/anirudh-os/palya/blob/8cc62f76f5223f13c73d4c141a1231d1b2…](https://github.com/anirudh-os/palya/blob/8cc62f76f5223f13c73d4c141a1231d1b29b7bf4/benchmarks/bench.sh)

> version = "0.4.0" edition = "2024"
>
> — [github.com/anirudh-os/palya/blob/8cc62f76f5223f13c73d4c141a1231d1b2…](https://github.com/anirudh-os/palya/blob/8cc62f76f5223f13c73d4c141a1231d1b29b7bf4/Cargo.toml)

</details>
