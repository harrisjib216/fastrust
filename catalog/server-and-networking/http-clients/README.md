# HTTP clients

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** reqwest.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Warpsock (Rust HTTP/1.1, HTTP/2, HTTP/3 and WebSocket client with Chrome/Firefox wire fingerprints; @postman-cs/warpsock on npm)**](jaredboynton-warpsock.md) | A browser-fingerprinting Rust HTTP client that streams 11-18% faster than reqwest with lower first-byte latency on loopback, and matches tokio-tungstenite on WebSocket echo. | A | ✅ Holds up |
| [**httpxr (httpx-compatible HTTP client with a Rust transport)**](bmsuisse-httpxr.md) | A port of httpx's API onto a Rust networking, TLS and compression stack, two to three times faster than httpx for sequential requests and much faster under concurrency. | C | ✅ Holds up |
| [**hyper-util (hyper's own client, used directly instead of reqwest)**](hyperium-hyper-util.md) | hyper's connection-pooling client without reqwest's layers: 1.4-1.6x the throughput at thousands of concurrent h2c requests on one core, but level with reqwest on sequential requests. | B | 🟡 Holds up in part |
| [**http_tls (Rust BoringSSL browser-impersonating HTTP client for Python)**](real-coder-xd-http-tls.md) | Browser-impersonating Rust HTTP client; its 1.2-2.4x over curl_cffi comes from a handful of live-internet requests, and its 21x parse figure is against BeautifulSoup's pure-Python parser. | C | 🟡 Holds up in part |
| [**impit for Node.js (browser-impersonating HTTP client in Rust, against got-scraping and undici)**](apify-impit.md) | Apify's reqwest/rustls client that impersonates browser TLS and HTTP/2 fingerprints; faster than got-scraping, slower than plain undici. | C | 🟡 Holds up in part |
| [**Reqsnaked (asyncio HTTP client on reqwest)**](deknowny-reqsnaked.md) | Rust reqwest-based asyncio HTTP client measured about 15% faster than aiohttp on ten sequential local requests in 2023; abandoned since. | C | 🟡 Holds up in part |
| [**ureq (blocking HTTP client)**](algesten-ureq.md) | Blocking HTTP client with a small dependency tree; no measured speed advantage over reqwest for sequential requests. | B | ❌ Doesn't hold up |
