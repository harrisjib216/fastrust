# Web crawling and scraping frameworks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Scrapy (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Frostwork (one-pass CSS/XPath extraction for Scrapy)**](scrapy-frostwork.md) | Scrapy project's streaming HTML extractor that answers a page's selectors in one pass without building a tree; 13.9x faster than Parsel per page on a private production corpus. | C | ✅ Holds up |
| [**kumo (async web crawling framework)**](wihlarkop-kumo.md) | Scrapy-style async crawler in Rust: 69x Scrapy and 3x Colly on a 0.08 s mock run, 4-31% faster on a real site, less memory. | A | 🟡 Holds up in part |
