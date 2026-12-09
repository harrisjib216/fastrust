# Zola (static site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `EUPL-1.2 AND MIT` · 🟢 active

> Single-binary Rust static site generator; 1.6x-1.9x faster than Hugo 0.169 from 100 to 10,000 pages in a 2026 third-party run, not the 4x often quoted.

| | |
|---|---|
| **Beats** | Hugo (Go): 0.169.0+extended in the 2026 run, unstated in the 2022 and 2023 runs, 0.88.1 in 2021; Jekyll 4.4.1 and Eleventy 3.1.8 in the 2026 run |
| **Claimed result** | seite benchmark (Apple M4 Pro, 2026-11-05, Zola 0.23.6 vs Hugo 0.169.0+extended, cold builds, median of 5): 100 pages 22 ms vs 42 ms; 1,000 pages 94 ms vs 148 ms; 5,000 pages 412 ms vs 640 ms; 10,000 pages 833 ms vs 1.49 s; Jekyll 2.93 s and Eleventy 4.21 s at 10,000 pages; peak RSS 248 MiB vs 692 MiB at 10,000 pages. That is 1.6x to 1.9x over Hugo, 3.5x over Jekyll and 5.1x over Eleventy at 10,000 pages (derived from page data). tqdev (2023, a real 50-page site): Hugo 178ms vs Zola 36ms, roughly a factor 4. ssg-bench (a handful of pages, each tool's own timer): Ryzen 9 5900X zola 19.79000 ms vs hugo 23.69000 ms; i5-2400S zola 58.75000 ms vs hugo 54.91304 ms; i5-3230M 49.95000 ms vs 53.23000 ms; Rockchip 3399 242.10000 ms vs 223.52000 ms. Klausmeier (2021, i5-4250U, 1349 posts, Zola highlighting off, Hugo on): Zola 1.17 s vs Hugo 3.87 s |
| **Workload** | Building a blog-style site from Markdown: in the 2026 run, generated posts with front matter, one to three tags, Lorem Ipsum paragraphs and a fenced code block at 100, 1,000, 5,000 and 10,000 pages with a minimal template per generator; in the older runs, a 50-page real site, a small themed site of five to nine pages, and a 13- to 1,349-post blog |
| **Metric** | Wall time of a cold build (output deleted before each run, untimed), median of 5 runs after 1 warm-up; peak RSS. ssg-bench uses each tool's self-reported build time |
| **Hardware** | Apple M4 Pro (14 cores), 48 GB RAM (2026 run); older runs on AMD Ryzen 9 5900X, Intel i5-2400S, i5-3230M, Rockchip 3399 and Intel i5-4250U |
| **OS** | macOS 27.2 (2026 run); Linux for the older runs |
| **Toolchain** | Zola 0.23.6 and Hugo 0.169.0+extended from Homebrew, hyperfine 2.0.0, Jekyll 4.4.1 (Ruby 3.4.1), Eleventy 3.1.8 (Node.js 20.18.2) |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Single binary for Linux, macOS and Windows |
| **Install** | Prebuilt binary from the GitHub releases, a package manager (brew install zola), or cargo build --release from a checkout |
| **Links** | [repository](https://github.com/getzola/zola) · [documentation](https://www.getzola.org/documentation/getting-started/overview/) · [benchmark](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md) |

## Verdict

Zola beat Hugo at every size in the most recent and most detailed run, a third-party harness from the seite project on an Apple M4 Pro: 22 ms vs 42 ms at 100 pages up to 833 ms vs 1.49 s at 10,000 pages, 1.6x to 1.9x, with Hugo also writing tag, category and RSS pages that Zola's setup skipped. The widely repeated 'Zola is 4x faster than Hugo' comes from one 50-page site where both finish in under 0.2 s, and a 2022 harness by the Blades author put the two within 20% of each other, with Hugo ahead on two of four machines.

**Why tier A:** The 2026 numbers come from a public hyperfine harness (bench/run-comparison.sh) at a pinned commit, with tool versions, the machine and the method stated. It is independent of both Zola and Hugo, though written by the team of a competing generator. The 2021-2023 data points are independent blog posts and a small public harness with less detail.

## Use it when

- You want a single-binary generator with Jinja-like templates and Sass and highlighting built in, and build time matters at thousands of pages
- You are leaving Jekyll or Eleventy: at 10,000 pages Zola built in 833 ms against 2.93 s and 4.21 s

## Skip it when

- You are on Hugo and speed is the only reason to move: the gap is under 2x, and under 0.2 s for sites of a thousand pages or fewer
- You need Hugo's flexible URL schemes, mature multilingual support or its theme ecosystem

## How it is fast

Zola is one native binary with its Markdown parser (pulldown-cmark), Tera templates, Sass compiler and syntax highlighter built in, so a build has no interpreter start-up or plugin loading. It reads each source file once and writes each page once, and renders pages in parallel. Against Hugo, which is also a compiled, parallel binary, the gap is a constant factor rather than an order of magnitude, and it narrows on small sites where start-up dominates.

## What it costs

- Fewer features and themes than Hugo; Tera templates rather than Go templates
- Code added after 0.22 is under the EUPL-1.2 rather than MIT

## Problems with the evidence

- The 2026 run is from the team behind seite, a competing generator; it ran on one desktop Mac with five runs per size, and the authors say to treat differences under about 10% as noise
- The generators did not do equal work: Hugo wrote RSS, tag and category pages; Zola wrote a sitemap, robots.txt and 404.html with no taxonomies; highlighting was off in both
- The '4x' figure is one 50-page site timed with the time command, with no versions or hardware given
- ssg-bench (last commit November 2022, tool versions not stated) parses each program's own reported build time on a site of a handful of pages, so start-up outside that timer is not counted
- Klausmeier's 2021 comparison ran Hugo with syntax highlighting and Zola without; he notes Zola would be roughly twice as slow with it on

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> The average site will be generated in less than a second, including Sass compilation and syntax highlighting.
>
> — [getzola.org/](https://www.getzola.org/)

> Pages    seite 0.21.2  Zola      Hugo      seite 0.21.1   100     23 ms         22 ms     42 ms     34 ms 1,000     83 ms         94 ms    148 ms    178 ms 5,000    344 ms        412 ms    640 ms    846 ms 10,000   712 ms        833 ms    1.49 s    1.84 s
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | zola | 833 ms | 831 ms ± 3 ms | 828 ms | 834 ms | 248 MiB | 1.17× | 1.17× | | hugo | 1.49 s | 1.50 s ± 0.02 s | 1.49 s | 1.53 s | 692 MiB | 2.10× | 2.10× |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | jekyll | 2.93 s | 2.94 s ± 0.05 s | 2.91 s | 3.02 s | 269 MiB | 4.11× | 4.11× | | eleventy | 4.21 s | 4.21 s ± 0.02 s | 4.19 s | 4.24 s | 357 MiB | 5.91× | 5.91× |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> Measured 2026-11-05 on one machine.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | Machine | Apple M4 Pro (14 cores), 48 GB RAM |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | Hugo | 0.169.0+extended (Homebrew) | | Zola | 0.23.6 (Homebrew) |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> - **Hugo** writes RSS, `sitemap.xml` and tag + category pages; highlighting is off (`codeFences = false`). - **Zola** writes `sitemap.xml`, `robots.txt` and `404.html`; no taxonomies configured, highlighting off.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> March 5, 2023
>
> — [tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo](https://www.tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo)

> As you can see I went from 178ms build time to 36ms build time (“real” or “wall clock” time), roughly a factor 4.
>
> — [tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo](https://www.tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo)

> I converted a (real) site with 50 pages from Hugo to Zola and measured the build times.
>
> — [tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo](https://www.tqdev.com/2023-zola-ssg-is-4x-faster-than-hugo)

> AMD Ryzen 9 5900X @ 3.7GHz, 12 physical cores, NVMe ``` blades: .91674 ms (±.09523), median = 0.915 ms zola: 19.79000 ms (±.47528), median = 20 ms hugo: 23.69000 ms (±1.21404), median = 24 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Intel Core i5-2400S @ 2.66GHz, 4 physical cores, HDD: ``` blades: 2.49836 ms (±.26011), median = 2.265 ms zola: 58.75000 ms (±5.31379), median = 54 ms hugo: 54.91304 ms (±19.44189), median = 48 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Intel Core i5-3230M @ 2.60GHz, 2 physical cores, SSD: ``` blades: 2.63907 ms (±.21769), median = 2.645 ms zola: 49.95000 ms (±2.32540), median = 49 ms hugo: 53.23000 ms (±2.45297), median = 53 ms
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> Rockchip 3399, 2+4 physical cores, eMMC: ``` blades: 10.11564 ms (±1.26302) zola: 242.10000 ms (±18.54804) hugo: 223.52000 ms (±27.17921)
>
> — [github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d…](https://github.com/grego/ssg-bench/blob/d07e946a249517784a0f62ea6653689c40d4323e/README.md)

> x86 is Intel NUC i5-4250U, 4 cores, max 2.6 GHz running Arch Linux 5.14.14
>
> — [eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs…](https://eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs-hugo-vs-zola)

> Hugo 1349 3.87 12.41 11.83 52.08
>
> — [eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs…](https://eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs-hugo-vs-zola)

> Zola 1349 1.17 1.09 3.75 3.67
>
> — [eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs…](https://eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs-hugo-vs-zola)

> I switched off syntax highlighting in Zola as well, otherwise Zola would be roughly two times slower.
>
> — [eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs…](https://eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs-hugo-vs-zola)

> 13th November 2021
>
> — [eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs…](https://eklausmeier.goip.de/blog/2021/11-13-performance-comparison-saaze-vs-hugo-vs-zola)

</details>
