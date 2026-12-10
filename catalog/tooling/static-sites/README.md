# Static site generators and docs builders

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Hugo, Jekyll or Docusaurus.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**seite (static site generator)**](seite-sh-seite.md) | Rust static site generator that built 100-10,000 pages 1.8x-2.1x faster than Hugo and tied or edged Zola in its own November 2026 macOS run. | A | ✅ Holds up |
| [**Brrrty (Eleventy-compatible static site generator, against 11ty)**](brrrty-brrrty.md) | Rust reimplementation of Eleventy that builds existing 11ty sites byte-for-byte identically about 2.6x-3.5x faster, including on CI runners. | C | ✅ Holds up |
| [**Docusaurus Faster (Rspack, SWC and Lightning CSS build for Docusaurus)**](facebook-docusaurus-faster.md) | Opt-in Docusaurus build on Rspack, SWC and Lightning CSS; 3x-4x faster cold builds on the Docusaurus team's own sites, about 2x in one independent CI report. | C | ✅ Holds up |
| [**merman (Mermaid diagram renderer)**](latias94-merman.md) | Headless Rust implementation of Mermaid parsing, layout and rendering; 33-46x faster than mermaid-cli per SVG export, 1.35-6.58x faster than mermaid.js in-process. | C | ✅ Holds up |
| [**Palya (static site generator)**](anirudh-os-palya.md) | A minimal Rust static site generator that builds a 7,500-post site 1.40x faster than Hugo once Hugo's extra feeds are disabled. | C | ✅ Holds up |
| [**mermaid-rs-renderer (mmdr, Mermaid to SVG without a browser)**](1jehuang-mermaid-rs-renderer.md) | Mermaid-to-SVG renderer in Rust; 48x to 973x faster than mermaid-cli per diagram, almost all of it by not launching Chromium. | A | 🟡 Holds up in part |
| [**Zola (static site generator)**](getzola-zola.md) | Single-binary Rust static site generator; 1.6x-1.9x faster than Hugo 0.169 from 100 to 10,000 pages in a 2026 third-party run, not the 4x often quoted. | A | 🟡 Holds up in part |
| [**Rspress (Rspack-based docs site generator)**](web-infra-dev-rspress.md) | React/MDX docs site generator built on Rspack; ties Docusaurus 3.10 on production builds in an independent 500-page test, with a dev server about 2.5x quicker to first page. | B | 🟡 Holds up in part |
| [**Blades (static site generator)**](grego-blades.md) | Minimal Rust static site generator with Mustache templates; about 20x faster than Hugo and Zola in its author's 2022 harness, but only on a site of a few pages. | C | 🟡 Holds up in part |
| [**pelers (@farhnkrnapratma/pelers: Rust port of the Pele Mermaid-to-SVG renderer, napi-rs and wasm)**](farhnkrnapratma-pelers.md) | A Rust port of the Pele Mermaid renderer: 2.2-2.4x faster than Pele on the server, but the 265x over Mermaid in the browser is Pele's design, since the wasm build ties the JS original. | C | 🟡 Holds up in part |
| [**Stuart**](w-henderson-stuart.md) | Small Rust static site generator; author's 2022 benchmark shows 0.95ms vs Hugo's 47ms on 2 pages, narrowing to 162ms vs 814ms at 1024 pages. | C | 🟡 Holds up in part |
| [**Zensical (successor to Material for MkDocs)**](zensical-zensical.md) | Rust-and-Python successor to Material for MkDocs claiming 4-5x faster rebuilds; its makers say first builds can be slower than MkDocs, and publish no timings. | D | 🟡 Holds up in part |
| [**mermaid-cli (Rust, @hao430/mermaid-cli)**](hao430-mermaid-cli.md) | Alpha Rust Mermaid renderer whose 3.7x-100x-faster-than-mmdc claims compare a real timing to estimated mmdc numbers it never ran. | D | ❌ Doesn't hold up |
| [**mkdocs (rusty-ssg's Rust MkDocs compiler crate)**](crates-io-crates-mkdocs.md) | A 0.0.0 Rust MkDocs reimplementation whose README claims 0.8s against MkDocs' 2.5s on a 100-page site, with no method and no public source. | D | ❌ Doesn't hold up |
| [**Rustyll (Jekyll-compatible static site generator)**](betterwebinit-rustyll.md) | Jekyll-compatible static site generator in Rust whose '10-100x faster than Jekyll' table has no method, hardware or benchmark code behind it. | D | ❌ Doesn't hold up |
| [**sphinx-ultra (Sphinx reimplementation)**](salioglu-sphinx-ultra.md) | A Rust reimplementation of sphinx-build whose early '16.7x faster than Sphinx' table was withdrawn: its HTML pages are still placeholders and no end-to-end numbers exist. | D | ❌ Doesn't hold up |
