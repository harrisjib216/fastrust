# Stuart

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Small Rust static site generator; author's 2022 benchmark shows 0.95ms vs Hugo's 47ms on 2 pages, narrowing to 162ms vs 814ms at 1024 pages.

| | |
|---|---|
| **Beats** | Hugo (version not stated) |
| **Claimed result** | 2 pages: Stuart 0.95ms vs Hugo 47ms ('nearly 50 times faster'); 1024 pages: 162ms vs 814ms ('still 5 times faster'); README: 'build times as low as 0.1ms per page' |
| **Workload** | Generated sites of 2 to 1024 pages (doubling), each page three paragraphs of lorem ipsum without styling plus a homepage listing all pages; build time reported by each tool's built-in timing, averaged over 100 runs. |
| **Metric** | full site build time (ms) |
| **Hardware** | "a fairly powerful Linux computer" (unspecified) |
| **OS** | Linux |
| **Measured** | 2022-09-03 |
| **Last commit** | 2026-08-27 |
| **Platforms** | Pre-built binaries for Windows and Linux; builds anywhere Cargo does |
| **Install** | cargo install stuart, or download a release binary |
| **Links** | [repository](https://github.com/w-henderson/stuart) · [documentation](https://github.com/w-henderson/stuart#readme) · [benchmark](https://whenderson.dev/blog/building-stuart/) |

## Verdict

The author's 2022 benchmark has Stuart building a 2-page site in 0.95ms against Hugo's 47ms ('nearly 50 times faster') and a 1024-page site in 162ms against 814ms ('still 5 times faster'). The pages are three paragraphs of unstyled lorem ipsum, each tool times itself with its own built-in benchmarking so the two numbers are not measured the same way, the Hugo version and machine are not given, and the large small-site gap is mostly Hugo's fixed start-up cost, as the author says. Stuart is also a much smaller tool than Hugo, and the numbers have not been refreshed since 2022.

**Why tier C:** First-party blog with a described method (page counts, 100-run averages) but no published benchmark scripts, Hugo version or hardware details beyond 'a fairly powerful Linux computer'.

## Use it when

- You want a minimal templated site from Markdown and JSON and value near-instant rebuilds

## Skip it when

- You rely on Hugo's themes, asset pipeline, image processing, taxonomies or i18n
- Your site is large enough that Hugo's start-up overhead is noise; the gap shrank to about 5x at 1024 pages

## How it is fast

The whole input directory is read once into an in-memory tree, parsing each file (HTML templates into tokens, Markdown, JSON) as it is loaded, and the build maps that tree to an output tree before writing it out, keeping I/O to a minimum. The feature set is small, so there is little configuration and set-up work before rendering, which dominates on tiny sites.

## What it costs

- Far smaller feature set and ecosystem than Hugo
- Many features require Git to be installed

## Problems with the evidence

- Each generator timed itself with its own built-in benchmarking, so the two figures do not measure exactly the same span
- Benchmark from September 2022 against an unstated Hugo version; Hugo has had many releases since
- Lorem-ipsum pages with no styling, assets or shortcodes are close to the best case for a minimal generator
- The README notes Stuart is an extremely new project and documentation is limited to the README

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> for a site with two pages, Stuart takes just 0.95ms to build the site, compared to Hugo's 47ms. This is nearly 50 times faster!
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> At 1024 pages, Stuart takes 162ms to build the site, compared to Hugo's 814ms. This is still 5 times faster
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> starting at 2 and doubling until 1024, with each page consisting of three paragraphs of lorem ipsum text without any styling. There will also be a homepage which lists all the other pages. The timing will be handled internally by Stuart and Hugo's built-in benchmarking tools, and the results will be averaged over 100 runs. I ran the benchmarks on a fairly powerful Linux computer
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> my hypothesis is that since Hugo is a much more complex project, the overhead of setting up the build system and parsing the configuration is far more noticeable when the build takes less time.
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> 3 September 2022
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> the input directory is copied into an in-memory tree structure. As the tree is constructed, each node is also parsed according to its file type.
>
> — [whenderson.dev/blog/building-stuart/](https://whenderson.dev/blog/building-stuart/)

> Stuart is a very fast and flexible static site generator, with build times as low as 0.1ms per page.
>
> — [github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b…](https://github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b3776660e/README.md)

> **Note:** Stuart is an extremely new project, so functionality and documentation are still being added.
>
> — [github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b…](https://github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b3776660e/README.md)

> Stuart requires Git to be installed for many of its features to work.
>
> — [github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b…](https://github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b3776660e/README.md)

> license = "MIT"
>
> — [github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b…](https://github.com/w-henderson/stuart/blob/6de103e4097872167540b446fe41240b3776660e/stuart/Cargo.toml)

</details>
