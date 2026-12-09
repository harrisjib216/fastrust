# Rspress (Rspack-based docs site generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `TypeScript, on the Rust-based Rspack bundler` · `MIT` · 🟢 active

> React/MDX docs site generator built on Rspack; ties Docusaurus 3.10 on production builds in an independent 500-page test, with a dev server about 2.5x quicker to first page.

| | |
|---|---|
| **Beats** | Docusaurus: webpack-based when Rspress 1.x made its claims; Docusaurus 3.10.2, which also builds with Rspack, in the independent test |
| **Claimed result** | Rspress 1.x docs: Rspack 5 to 10 times more efficient than traditional bundlers; mdx-rs nearly 20 times more efficient than the JS MDX compiler (chart only). Rspress 2 docs: 5 to 10 times faster than traditional JavaScript bundlers; persistent cache improves warm build speed by 30%-60%. DSRPT (Sep 10, 2026; 500 pages; 2 vCPUs, 7 GB of RAM; Rspress 2.0.21 vs Docusaurus 3.10.2): production build without cache 31.4 s, 26.5 s vs 32.0 s, 31.3 s; with cache kept 15.2 s vs 21.3 s; dev server until a deep page loads 5.2 s, 5.7 s vs 13.4 s, 14.2 s, about 2.5x (derived from page data) |
| **Workload** | 500 generated Markdown pages (each with a table, two code blocks and six sections) in fresh default-template projects: production build without and with cache, and dev server start until page 250 or 400 loads |
| **Metric** | Wall time, two runs each |
| **Hardware** | Linux cloud VM, 2 vCPUs, 7 GB RAM |
| **OS** | Linux |
| **Toolchain** | Node.js 22; Rspress 2.0.21; Docusaurus 3.10.2 with the v4 future flag (Rspack bundler) |
| **Measured** | 2026-09-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js on Linux, macOS and Windows (Rspack ships prebuilt native binaries) |
| **Install** | npm create rspress@latest |
| **Links** | [repository](https://github.com/web-infra-dev/rspress) · [documentation](https://rspress.rs/guide/start/introduction) · [benchmark](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick) |

## Verdict

Rspress's docs claim better build performance than Docusaurus, credited in 1.x to Rspack (5 to 10 times faster than JavaScript bundlers) and a Rust MDX compiler (nearly 20 times, shown only as a chart), but publish no Rspress-vs-Docusaurus numbers. In an independent 500-page test against Docusaurus 3.10.2, cold production builds were a draw (26.5-31.4 s vs 31.3-32.0 s), cached builds took 15.2 s vs 21.3 s, and the dev server was about 2.5x quicker to show a page because Rspress compiles pages lazily. Rspress 2.0 dropped the Rust MDX compiler.

**Why tier B:** The head-to-head numbers come from a web agency with no stake in either project, with both versions, the content and the machine stated. Two runs per measurement and no published harness keep it from A; the project's own speed claims have no numbers against Docusaurus.

## Use it when

- Large React/MDX docs sites where waiting for the dev server after each restart is the pain: lazy compilation keeps start-up roughly flat as pages are added
- You want llms.txt and per-page Markdown output built in

## Skip it when

- You are on Docusaurus 3.6+ with Docusaurus Faster and want faster production builds: the independent test found them a draw
- You depend on Docusaurus's plugin ecosystem or need right-to-left locales

## How it is fast

Rspress bundles with Rspack, the Rust webpack-compatible bundler, so module resolution, transpiling (SWC) and minification run as multithreaded native code. In development it turns on lazy compilation, so only the page being opened is compiled, and production builds reuse a persistent cache. Rspress 1.x also parsed MDX with mdx-rs, a Rust port of the MDX compiler; 2.0 went back to the JavaScript MDX toolchain. Docusaurus 3.6+ adopted the same Rspack bundler, which closed most of the production-build gap.

## What it costs

- Smaller plugin ecosystem and community than Docusaurus
- Rspress 2.0 had breaking changes from 1.x (merged packages, redesigned theme)

## Problems with the evidence

- The independent test is one 500-page synthetic site on a 2-vCPU VM with two runs each; the Docusaurus template also built a sample blog (528 HTML files against 511)
- No published measurement compares Rspress with webpack-based Docusaurus, which is what the 1.x claims were about
- The mdx-rs 20x figure was only in a chart image, and mdx-rs is no longer used in Rspress 2
- The 5 to 10 times figure is Rspack's general claim against JavaScript bundlers, not a measurement of Rspress

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Rspack is a Bundler based on Rust, with built-in multiple performance optimization methods, such as multi-threaded parallel compilation, incremental compilation, etc., which are 5 to 10 times more efficient than traditional packaging tools in the community.
>
> — [github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636…](https://github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636542f2ab6917/packages/document/docs/en/guide/start/introduction.mdx)

> This compiler is nearly 20 times more efficient than the JS version of the compiler in the community:
>
> — [github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636…](https://github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636542f2ab6917/packages/document/docs/en/guide/start/introduction.mdx)

> 1. Rspress uses [mdx-rs](https://github.com/web-infra-dev/mdx-rs) by default to provide better build performance.
>
> — [github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636…](https://github.com/web-infra-dev/rspress/blob/276fd05c3835214b6acb167a8d636542f2ab6917/packages/document/docs/en/guide/start/introduction.mdx)

> 1. Rspress provides better build performance through lazyCompilation and persistent cache, achieving millisecond-level cold starts.
>
> — [github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c524784…](https://github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c5247843b0cac82871/website/docs/en/guide/start/introduction.mdx)

> making it 5 to 10 times faster than traditional JavaScript bundlers in many scenarios.
>
> — [github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c524784…](https://github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c5247843b0cac82871/website/docs/en/guide/start/introduction.mdx)

> reusing previous compilation results during warm starts to improve build speed by 30%-60%.
>
> — [github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c524784…](https://github.com/web-infra-dev/rspress/blob/3980dab6afe169662baad8c5247843b0cac82871/website/docs/en/guide/start/introduction.mdx)

> Sep 10, 2026
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> We generated 500 Markdown pages, each with a table, two code blocks and six sections, and dropped the same set into a fresh Rspress 2.0.21 project and a fresh Docusaurus 3.10.2 project.
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> The Docusaurus template now ships with its v4 future flag switched on, which turns on the Rspack bundler, so this is Rspack against Rspack.
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> The machine was a small Linux cloud box: 2 vCPUs, 7 GB of RAM, Node 22.
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> Production build, no cache (two runs) 31.4 s, 26.5 s 32.0 s, 31.3 s Production build, cache kept 15.2 s 21.3 s Dev server, until page 250 or 400 loads (two runs) 5.2 s, 5.7 s 13.4 s, 14.2 s
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> The production build is a draw.
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

> The Rust MDX parser was dropped, the separate packages were merged into @rspress/core , and the theme was redesigned.
>
> — [dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rsp…](https://dsrpt.com.au/think-tank/docusaurus-alternatives-in-2026-and-why-rspress-is-our-pick)

</details>
