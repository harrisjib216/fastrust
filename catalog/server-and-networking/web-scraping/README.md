# Web crawling and scraping frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Scrapy (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Frostwork (one-pass CSS/XPath extraction for Scrapy)**](scrapy-frostwork.md) | Scrapy project's streaming HTML extractor that answers a page's selectors in one pass without building a tree; 13.9x faster than Parsel per page on a private production corpus. | C | ✅ Holds up |
| [**kumo (async web crawling framework)**](wihlarkop-kumo.md) | Scrapy-style async crawler in Rust: 69x Scrapy and 3x Colly on a 0.08 s mock run, 4-31% faster on a real site, less memory. | A | 🟡 Holds up in part |
| [**servo-fetch (headless page fetcher and extractor on the Servo engine)**](konippi-servo-fetch.md) | Single-binary JS-rendering page fetcher built on Servo; 2.4x to 2.8x faster than Node.js Playwright per fetch, but on par with chrome-headless-shell invoked directly. | A | 🟡 Holds up in part |
| [**Obscura (headless browser engine for scraping and AI agents)**](h4ckf0r0day-obscura.md) | Rust headless browser on V8; 9-16x faster than cold headless Chrome on small test pages, but about 2.5x slower at the median on 98 live sites, with 3x less memory. | C | 🟡 Holds up in part |
| [**MudFish (polite web crawler in Rust with Python bindings)**](mullassery-mudfish.md) | Rust HTTP crawler with robots.txt, per-host rate limits and SSRF guards; claims ~1.3x faster than Scrapy on one live site, with no data published. | D | 🟡 Holds up in part |
