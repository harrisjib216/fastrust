# Docusaurus Faster (Rspack, SWC and Lightning CSS build for Docusaurus)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `TypeScript, running Rust tools (Rspack, SWC, Lightning CSS) through their Node.js bindings` · `MIT` · 🟢 active

> Opt-in Docusaurus build on Rspack, SWC and Lightning CSS; 3x-4x faster cold builds on the Docusaurus team's own sites, about 2x in one independent CI report.

| | |
|---|---|
| **Beats** | Docusaurus 3 with its default build ('Docusaurus Slower'): webpack, Babel, Terser and cssnano, optionally with webpack's persistent cache for rebuilds |
| **Claimed result** | Docusaurus 3.6 (November 4, 2024): production builds 2 to 4 times faster; React Native website 3.04x, Babel website 3.27x, Lexical website 2x. Docusaurus 3.8 (May 26, 2025), all Faster flags on: ReactNative.dev (~2000 pages) cold build 120s vs 31s (3.8 × faster), warm rebuild 33s with webpack's cache vs 17s; docusaurus.io cold 146s vs 42s (3.5 × faster), warm 45s vs 24s. Rspack persistent cache: bundling ~2-5× faster on rebuilds; SSG worker threads: static site generation ~2× faster on a MacBook Pro M3. bitExpert (independent, December 10, 2024): CI build from about 8 minutes to about 4 minutes |
| **Workload** | Production builds (docusaurus build) of real Docusaurus sites: the React Native, Babel and Lexical websites and docusaurus.io itself (about 2,000 pages for React Native), cold and with a warm cache; independently, the bitExpert company blog built in CI |
| **Metric** | Total build wall time, cold and warm |
| **Hardware** | Not stated for the site builds; MacBook Pro M3 for the worker-thread figure; CI runner for the bitExpert report |
| **Toolchain** | Docusaurus 3.6 and 3.8 with @docusaurus/faster (Rspack, SWC loader and minifier, Lightning CSS minifier) |
| **Measured** | 2025-05-26 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Node.js on Linux, macOS and Windows (prebuilt native binaries for the Rust tools) |
| **Install** | npm install @docusaurus/faster, then set future: { faster: true } in docusaurus.config.js (experimental_faster before 3.10); on by default for new sites and in Docusaurus v4 |
| **Links** | [repository](https://github.com/facebook/docusaurus) · [documentation](https://docusaurus.io/blog/releases/3.6) · [benchmark](https://docusaurus.io/blog/releases/3.8) |

## Verdict

The Docusaurus team's 3.6 post promised production builds 2 to 4 times faster and showed 2x to 3.27x on three community sites; its 3.8 follow-up measured cold builds of the ~2,000-page React Native site falling from 120 s to 31 s and of docusaurus.io from 146 s to 42 s. An unrelated team reported its CI build halving, from about 8 to about 4 minutes. The later, larger numbers include JavaScript-side changes (SSG worker threads, Rspack's persistent cache) shipped under the same flag, not only the Rust tools.

**Why tier C:** First-party release posts with per-site numbers and linked pull requests on the measured sites, but no published harness, hardware only for the worker-thread figure (a MacBook Pro M3), and run counts not stated. The one independent report gives rounded CI times with no detail.

## Use it when

- Any Docusaurus 3 site whose build takes minutes: it is a dependency and a config flag, and it becomes the default in v4
- Large sites in CI, where bundling is minutes of the build; the team also reports lower memory use

## Skip it when

- You rely on plugins that modify webpack internals that Rspack does not implement; they need Rspack-compatible versions first
- Small sites, where the build is already seconds and most of it is page rendering rather than bundling

## How it is fast

The flag swaps Docusaurus's webpack bundler for Rspack, Babel for SWC when transpiling, Terser for the SWC minifier and cssnano for Lightning CSS, so bundling and minifying the client and server bundles run as multithreaded native code instead of single-threaded JavaScript. Later releases added Rspack's persistent cache for rebuilds and a Node.js worker-thread pool for rendering each page to HTML, which is JavaScript work the Rust tools do not touch.

## What it costs

- A breaking change for plugins that configure webpack or Babel directly
- Native binaries per platform under the Node.js packages

## Problems with the evidence

- First-party numbers; the per-site pull requests are linked from the posts but their measurement details are not on the release pages
- The 3.8 cold-build figures include SSG worker threads and other non-Rust optimizations under the same flag, so they overstate what the Rust tools alone contribute
- The 3.6 sample is three sites; '2 to 4 times' is the team's summary of them
- The independent bitExpert figure is a rounded CI time and does not say what else the pipeline does

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> November 4, 2024
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> Benchmarks on community site show that you can expect your production site to build ⚡️ 2 to 4 times faster
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> React Native website : 3.04x faster
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> Babel website : 3.27x faster
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> Lexical website : 2x faster
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> We think it's not a problem for the adoption of Rspack considering a cold Rspack build is usually as fast as a warm Webpack build using persistent caching.
>
> — [docusaurus.io/blog/releases/3.6](https://docusaurus.io/blog/releases/3.6)

> May 26, 2025
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> Here's an updated benchmark showing the global Docusaurus Faster impact on total build time for a site with ~2000 pages:
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> ReactNative.dev Cold Build Warm Rebuild 🐢 Docusaurus Slower 120s (baseline) 33s (3.6 × faster) ⚡️ Docusaurus Faster 31s (3.8 × faster) 17s (7 × faster)
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> Docusaurus.io Cold Build Warm Rebuild 🐢️ Docusaurus Slower 146s (baseline) 45s (3.2 × faster) ⚡️ Docusaurus Faster 42s (3.5 × faster) 24s (6.1 × faster)
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> On average, you can expect your site's bundling time to be ~2-5× faster on rebuilds
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> On average, you can expect your site's static site generation time to be ~2× times faster
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> This was measured on a MacBook Pro M3 and result may vary depending on your CI.
>
> — [docusaurus.io/blog/releases/3.8](https://docusaurus.io/blog/releases/3.8)

> This includes Rspack, SWC, LightningCSS, and other optimizations.
>
> — [docusaurus.io/blog/releases/3.10](https://docusaurus.io/blog/releases/3.10)

> Docusaurus Faster will be enabled by default in Docusaurus v4
>
> — [docusaurus.io/blog/releases/3.10](https://docusaurus.io/blog/releases/3.10)

> December 10, 2024
>
> — [blog.bitexpert.de/blog/docusaurus_faster](https://blog.bitexpert.de/blog/docusaurus_faster)

> In our case, Docusaurus Faster reduced the build time from about 8 minutes to about 4 minutes.
>
> — [blog.bitexpert.de/blog/docusaurus_faster](https://blog.bitexpert.de/blog/docusaurus_faster)

</details>
