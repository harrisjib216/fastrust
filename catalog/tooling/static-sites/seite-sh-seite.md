# seite (static site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust static site generator that built 100-10,000 pages 1.8x-2.1x faster than Hugo and tied or edged Zola in its own November 2026 macOS run.

| | |
|---|---|
| **Beats** | Hugo 0.169.0+extended (Go), and Zola 0.23.6 as the fastest Rust peer; Jekyll 4.4.1, Eleventy 3.1.8 and Astro 5.18.2 also measured |
| **Claimed result** | Cold build, median of 5 (Apple M4 Pro, 2026-11-05), seite 0.21.2 vs Zola vs Hugo: 100 pages 23 ms vs 22 ms vs 42 ms; 1,000 pages 83 ms vs 94 ms vs 148 ms; 5,000 pages 344 ms vs 412 ms vs 640 ms; 10,000 pages 712 ms vs 833 ms vs 1.49 s. Hugo 0.169 takes 1.8–2.1× seite 0.21.2's time; Zola takes 1.14× at 1,000 pages, 1.20× at 5,000 and 1.17× at 10,000. Peak RSS at 10,000 pages: 301 MiB vs 248 MiB vs 692 MiB. Against seite 0.21.1: 1.84 s down to 712 ms at 10,000 pages |
| **Workload** | Generated blog posts with front matter, one to three of 20 tags, three to five Lorem Ipsum paragraphs and one fenced Rust code block, at 100, 1,000, 5,000 and 10,000 pages, with a minimal template per generator |
| **Metric** | Wall time of a cold build (output deleted in hyperfine's untimed prepare step), median of 5 runs after 1 warm-up; peak RSS |
| **Hardware** | Apple M4 Pro (14 cores), 48 GB RAM |
| **OS** | macOS 27.2 |
| **Toolchain** | seite 0.21.2 built with cargo build --release; Hugo 0.169.0+extended and Zola 0.23.6 from Homebrew; hyperfine 2.0.0 |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Single binary for Linux, macOS and Windows |
| **Install** | cargo install seite, or the install script from seite.sh |
| **Links** | [repository](https://github.com/seite-sh/seite) · [documentation](https://seite.sh/blog/static-site-generator-benchmark) · [benchmark](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md) |

## Verdict

The project's November 2026 run matches its claims: seite 0.21.2 built cold in 23 ms to 712 ms from 100 to 10,000 pages against Hugo's 42 ms to 1.49 s (1.8x to 2.1x), and edged Zola by 14% to 20% at 1,000 pages and up while tying it at 100 pages. The write-up itself flags the 1,000-page lead as within run-to-run noise and the result as macOS-only.

**Why tier A:** Public hyperfine harness (bench/run-comparison.sh) at a pinned commit, with every generator's version, the machine, the run count and the per-generator settings stated, and a full results table with spread and peak memory. First-party: written by seite's maintainers.

## Use it when

- You want a single-binary generator that also emits llms.txt, Markdown copies, feeds and a search index, without giving up Hugo-beating build times
- Sites in the thousands of pages, where the gap to Hugo is over half a second

## Skip it when

- You are on Zola and speed is the reason: the gap is 14% to 20% at 1,000 pages and up and nothing at 100
- Sites under about a thousand pages, where every Rust and Go generator in the run finished in about 150 ms or less

## How it is fast

A single Rust binary that parses Markdown and renders Tera templates in parallel. Version 0.21.2 closed a 2.2x gap to Zola by fixing file I/O, not parsing: rendered pages now stay in memory through post-processing so each is written once instead of written, read back and rewritten, generated files are written in the background, and on macOS bulk writes go through a pool of four threads because file creation there is kernel-bound and more threads contend.

## What it costs

- Keeping pages in memory until post-processing raised peak memory by up to 14% over 0.21.1
- A young project with a far smaller theme and plugin ecosystem than Hugo or Zola

## Problems with the evidence

- First-party benchmark on one desktop Mac with five runs per size; the authors say to treat differences under about 10% as noise and that the 1,000-page lead over Zola shrank to 4% in another run
- macOS only: the four-thread writer pool is macOS-specific and Linux and Windows were not measured
- Generators did unequal work: seite also highlighted code, checked links and wrote Markdown copies, feeds and a search index; Hugo wrote RSS, tag and category pages; Zola wrote no taxonomies
- Synthetic Lorem Ipsum content with a minimal template; with seite's default theme the 10,000-page build took 963 ms

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Pages    seite 0.21.2  Zola      Hugo      seite 0.21.1   100     23 ms         22 ms     42 ms     34 ms 1,000     83 ms         94 ms    148 ms    178 ms 5,000    344 ms        412 ms    640 ms    846 ms 10,000   712 ms        833 ms    1.49 s    1.84 s
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> - **seite 0.21.2 is the fastest at 1,000 pages and above**: Zola 0.23.6 takes 1.14× seite's median time at 1,000 pages, 1.20× at 5,000 and 1.17× at 10,000. At 100 pages the two are within noise (Zola 22 ms, seite 23 ms). The 1,000-page lead varies between runs: in an earlier quiet run the same evening it was 4%.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> - **Hugo 0.169** takes 1.8–2.1× seite 0.21.2's time.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | **seite 0.21.2** | **712 ms** | 713 ms ± 5 ms | 708 ms | 719 ms | 301 MiB | 1.00× | 1.00× | | zola | 833 ms | 831 ms ± 3 ms | 828 ms | 834 ms | 248 MiB | 1.17× | 1.17× | | hugo | 1.49 s | 1.50 s ± 0.02 s | 1.49 s | 1.53 s | 692 MiB | 2.10× | 2.10× |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> Measured 2026-11-05 on one machine.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> | Machine | Apple M4 Pro (14 cores), 48 GB RAM |
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> - **Desktop machine, not an isolated runner**: CPU frequency was not pinned and other apps were open. Treat differences under ~10% as noise.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> On macOS seite now writes with 4 threads: file creation there is kernel-bound, and 8–14 writer threads were slower than 4 because they contend in the kernel.
>
> — [github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a61445…](https://github.com/seite-sh/seite/blob/a04ca0a1baaa5c4b88fe82c79b0a40a614458fd8/bench/RESULTS.md)

> In this static site generator benchmark, on this machine, at 5,000 pages and up: yes, Zola took 17% to 20% longer, clearly above the noise. At 1,000 pages seite led too, but by a margin that moved between runs, and at 100 pages the two are even.
>
> — [seite.sh/blog/static-site-generator-benchmark](https://seite.sh/blog/static-site-generator-benchmark)

> We haven't benchmarked Linux or Windows for this release, so we don't have numbers for them.
>
> — [seite.sh/blog/static-site-generator-benchmark](https://seite.sh/blog/static-site-generator-benchmark)

</details>
