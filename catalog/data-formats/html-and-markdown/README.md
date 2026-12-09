# HTML and Markdown

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** html5ever/scraper for HTML, pulldown-cmark for Markdown.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ferromark (Markdown to HTML)**](sebastian-software-ferromark.md) | Arena-based CommonMark and GFM renderer that its authors measured at 2.35x-2.72x pulldown-cmark's throughput and 5x-7x comrak's. | A | ✅ Holds up |
| [**pulldown-cmark (CommonMark pull parser)**](pulldown-cmark-pulldown-cmark.md) | Rust's default CommonMark parser: renders Markdown to HTML 1.05x-1.8x faster than md4c (C) and about 3.8x faster than comrak, though ferromark is now 2.3x-2.7x faster still. | A | ✅ Holds up |
| [**pyromark (Markdown to HTML, Python package)**](monosans-pyromark.md) | pulldown-cmark for Python; renders Markdown to HTML 86-367x faster than the pure-Python parsers (mistune, markdown-it-py, Markdown) and 2.6x faster than cmarkgfm. | A | ✅ Holds up |
| [**rsdom (jsdom fork with an html5ever core as a native addon or WebAssembly, against jsdom and happy-dom)**](sagiereder-rsdom.md) | Drop-in jsdom fork with an html5ever core (native or WebAssembly) and cached selectors and styles: 4.3x faster than jsdom and 3.7x than happy-dom over 47 scenarios. | A | ✅ Holds up |
| [**Rusteerio (Cheerio API on a Rust core)**](context-dot-dev-rusteerio.md) | Drop-in Cheerio replacement whose parsing, selectors and serialization run in Rust; about 4x Cheerio's single-core extraction rate, 2.2x on a fuller pipeline. | A | ✅ Holds up |
| [**html-scrub (HTML sanitizing and HTML-to-Markdown for JavaScript runtimes)**](imnitish-dev-html-scrub.md) | Rust (ammonia and htmd) HTML sanitizer and HTML-to-Markdown converter for JavaScript that measured 1.5x-2x faster than sanitize-html and 4x-8x faster than turndown on real pages. | C | ✅ Holds up |
| [**MarkupEver (HTML and XML parsing, Python package)**](awolverp-markupever.md) | An html5ever-based HTML/XML parser for Python; 7.3x faster parsing and about 10x faster CSS selection than BeautifulSoup, but slower than lxml/Parsel by its own numbers. | C | ✅ Holds up |
| [**sparkdown (CommonMark renderer in Rust, WebAssembly build against markdown-it and marked)**](momiji-rs-sparkdown.md) | Zero-dependency CommonMark renderer in Rust whose SIMD WebAssembly build rendered the 198 KB CommonMark spec 5.0x faster than markdown-it and 5.7x faster than marked in Node. | C | ✅ Holds up |
| [**html5ever (Servo's HTML5 parser)**](servo-html5ever.md) | Servo's spec-compliant HTML5 parser: the README's C-like speed held against Gumbo (1.36x faster) but not MyHTML (6.2x slower) in the only C comparison, from 2016. | B | 🟡 Holds up in part |
| [**lol_html (streaming HTML rewriter)**](cloudflare-lol-html.md) | Cloudflare's spec-following streaming HTML rewriter; a 2022 third-party run had it 4x-7.9x faster than html5ever's tokenizer with nothing to rewrite. | B | 🟡 Holds up in part |
| [**DOMOxide (HTML sanitizer in Rust/WebAssembly, against DOMPurify on jsdom)**](ppmpreetham-domoxide.md) | Rust/html5ever HTML sanitizer in WebAssembly with a DOMPurify-compatible API; ~21-150x faster than DOMPurify, but only against DOMPurify running on jsdom in Node. | C | 🟡 Holds up in part |
| [**html-to-markdown-rs (Kreuzberg/Xberg HTML to Markdown converter)**](xberg-io-html-to-markdown.md) | Rust rewrite of a markdownify-derived Python converter; much faster than its Python v1 and than Turndown, but several times slower than mdream in mdream's benchmark. | C | 🟡 Holds up in part |
| [**markdown-it-pyrs (Markdown parsing, Python package)**](chrisjsewell-markdown-it-pyrs.md) | A Python interface to markdown-it.rs; about 20x faster than markdown-it-py on the CommonMark spec, but beta, with wheels only up to CPython 3.12. | C | 🟡 Holds up in part |
| [**mdream (HTML to Markdown, Rust engine)**](harlan-zw-mdream.md) | HTML-to-Markdown converter with a single-pass Rust engine; 6x to 10x faster than htmd and html2md in its own tables, but the "fastest" claim skips fast_html2md. | C | 🟡 Holds up in part |
| [**meon-md (meon flat parsing engine)**](vgnapuga-meon.md) | A declarative flat-parsing engine whose Markdown-subset parser reads input 3x-12x faster than pulldown-cmark, but is not CommonMark and builds no tree. | C | 🟡 Holds up in part |
| [**readabilityrs (Rust port of Mozilla Readability)**](theiskaa-readabilityrs.md) | Rust port of Firefox Reader View's article extractor; 1.3x to 3.6x faster than Readability.js on pages over about 140 KB, but up to 3.7x slower on small pages. | C | 🟡 Holds up in part |
| [**scrape-rs (scrape-core)**](bug-ops-scrape-rs.md) | HTML parsing and CSS-selector library for Rust, Python and Node; claims 2-3x faster parsing than Rust parsers, but only its Python comparisons come with code. | C | 🟡 Holds up in part |
| [**tl (non-spec-compliant HTML DOM parser)**](y21-tl.md) | Zero-copy HTML DOM parser that built a tree about 10x faster than html5ever tokenized the same page in its author's 2022 run, by not following the HTML spec. | C | 🟡 Holds up in part |
| [**rushdown (CommonMark/GFM parser and renderer)**](yuin-rushdown.md) | goldmark's author's extensible Markdown parser; its README shows it beating pulldown-cmark, but the pulldown-cmark timing also includes a comrak render. | C | ❌ Doesn't hold up |
