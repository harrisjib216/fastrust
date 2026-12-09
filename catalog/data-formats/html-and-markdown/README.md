# HTML and Markdown

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** html5ever/scraper for HTML, pulldown-cmark for Markdown.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ferromark (Markdown to HTML)**](sebastian-software-ferromark.md) | Arena-based CommonMark and GFM renderer that its authors measured at 2.35x-2.72x pulldown-cmark's throughput and 5x-7x comrak's. | A | ✅ Holds up |
| [**lol_html (streaming HTML rewriter)**](cloudflare-lol-html.md) | Cloudflare's spec-following streaming HTML rewriter; a 2022 third-party run had it 4x-7.9x faster than html5ever's tokenizer with nothing to rewrite. | B | 🟡 Holds up in part |
| [**html-to-markdown-rs (Kreuzberg/Xberg HTML to Markdown converter)**](xberg-io-html-to-markdown.md) | Rust rewrite of a markdownify-derived Python converter; much faster than its Python v1 and than Turndown, but several times slower than mdream in mdream's benchmark. | C | 🟡 Holds up in part |
| [**mdream (HTML to Markdown, Rust engine)**](harlan-zw-mdream.md) | HTML-to-Markdown converter with a single-pass Rust engine; 6x to 10x faster than htmd and html2md in its own tables, but the "fastest" claim skips fast_html2md. | C | 🟡 Holds up in part |
| [**scrape-rs (scrape-core)**](bug-ops-scrape-rs.md) | HTML parsing and CSS-selector library for Rust, Python and Node; claims 2-3x faster parsing than Rust parsers, but only its Python comparisons come with code. | C | 🟡 Holds up in part |
| [**tl (non-spec-compliant HTML DOM parser)**](y21-tl.md) | Zero-copy HTML DOM parser that built a tree about 10x faster than html5ever tokenized the same page in its author's 2022 run, by not following the HTML spec. | C | 🟡 Holds up in part |
| [**rushdown (CommonMark/GFM parser and renderer)**](yuin-rushdown.md) | goldmark's author's extensible Markdown parser; its README shows it beating pulldown-cmark, but the pulldown-cmark timing also includes a comrak render. | C | ❌ Doesn't hold up |
