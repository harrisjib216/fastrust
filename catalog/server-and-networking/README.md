# Server and networking

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Web frameworks](web-frameworks/README.md)

**The default:** axum on hyper and Tokio.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Campfire in Rust (port of ONCE Campfire)**](web-frameworks/basecamp-once-campfire-rust.md) | Rust port of Basecamp's ONCE Campfire chat app on the same SQLite data and cookies; 9-26x the Rails app's page throughput and a 10x faster cold start. | A | ✅ Holds up |
| [**ferrings (io_uring HTTP and TCP transport for Node.js, in Rust through napi-rs)**](web-frameworks/avifenesh-ferrings.md) | io_uring transport for Node.js in Rust: 2.0-2.5x the throughput of Node's http and net on loopback, with about half the syscalls per connection. | A | ✅ Holds up |
| [**Oxidize (Rust routes inside a Symfony app)**](web-frameworks/dziulatex-oxidize.md) | An experimental bridge for moving Symfony routes to Rust, inside the PHP request or in an axum server in front of php-fpm: 6-21x on CPU- and memory-heavy endpoints, nothing on trivial ones. | A | ✅ Holds up |
| [**rxpress (Express 5-compatible Node.js server with an HTTP/TLS engine in Rust via N-API)**](web-frameworks/denerfernandes-rxpress.md) | Express 5's API on a Rust HTTP engine: 37-87% less CPU per request and about a third to a half less peak memory than Express 5 on minimal handlers, by its own careful benchmarks. | A | ✅ Holds up |
| [**matchit (radix-tree URL router)**](web-frameworks/ibraheemdev-matchit.md) | Zero-copy radix-tree URL router (the one inside axum) that matched 130 routes in 2.4 µs, about 186x faster than actix-router and 20x faster than route-recognizer in its own benchmark. | B | ✅ Holds up |
| [**PostHog feature-flags service (Rust rewrite of the Django flag endpoints)**](web-frameworks/posthog-posthog-feature-flags.md) | PostHog's feature-flag endpoints moved from Django to Rust: p99 latency 10.6x lower for evaluation and p50 10x lower for local-evaluation polling, on far fewer pods. | C | ✅ Holds up |
| [**simoom (embeddable HTTP/1.1, HTTP/2 and HTTP/3 server without external crates)**](web-frameworks/cameleering-simoom.md) | Dependency-free embeddable HTTP server that beat hyper on start-up, per-connection memory and CPU per request in a same-droplet campaign, with its losses published. | C | ✅ Holds up |
| [**actix-web 4**](web-frameworks/actix-actix-web.md) | Mature Rust web framework that beats default-config axum 1.1-2.6x on small-request benchmarks; the lead shrinks to ~15% once a database is involved. | A | 🟡 Holds up in part |
| [**hyper (raw server, without axum)**](web-frameworks/hyperium-hyper.md) | Serving straight from hyper beats axum 1.4-3.5x on trivial handlers, but the gap is 6% on JSON and reverses on TechEmpower fortunes. | A | 🟡 Holds up in part |
| [**hyperlane**](web-frameworks/hyperlane-dev-hyperlane.md) | Tokio-based web framework with its own HTTP stack that beats default axum 1.2x on a three-route hello-world benchmark, the only independent numbers published for it. | A | 🟡 Holds up in part |
| [**may_minihttp (HTTP/1.1 server on stackful coroutines)**](web-frameworks/xudong-huang-may-minihttp.md) | Minimal HTTP/1.1 server on the may coroutine runtime; tops TechEmpower plaintext but leads axum by only 14-19% on JSON and fortunes. | A | 🟡 Holds up in part |
| [**ntex (web framework, actix-web fork)**](web-frameworks/ntex-rs-ntex.md) | actix-style web framework that beats default-config axum 1.3-2.2x on HttpArena but is within 2-9% of thread-per-core axum on TechEmpower. | A | 🟡 Holds up in part |
| [**ohkami**](web-frameworks/ohkami-rs-ohkami.md) | Runtime-agnostic Rust web framework with its own HTTP/1 stack that beats default axum 1.2-1.3x on trivial routing but trailed it on TechEmpower's database tests. | A | 🟡 Holds up in part |
| [**xitca-web (HTTP library and web framework)**](web-frameworks/hfqr-xitca-web.md) | Rust web framework with its own HTTP stack; ahead of axum on pipelined plaintext in TechEmpower, level on JSON and fortunes. | A | 🟡 Holds up in part |
| [**Encore.ts (TypeScript backend framework on a Rust/Tokio/Hyper runtime)**](web-frameworks/encoredev-encore.md) | TypeScript backend framework whose Rust runtime handles HTTP and validation: 9x Express's req/s in its own hello-world benchmark, about 2x Fastify's. | C | 🟡 Holds up in part |
| [**fasterapi (FastAPI drop-in with a Rust Hyper/Tokio host and router, PyPI: fasterapi-rs)**](web-frameworks/seyamalam-fasterapi.md) | A FastAPI-compatible framework with a Rust HTTP host and router; about 1.35x the RPS of FastAPI+uvicorn in one loopback run, with a worse p99. | C | 🟡 Holds up in part |
| [**Laravel Rust (Laravel for Rust web framework)**](web-frameworks/laravel-rust-framework.md) | Laravel's full-stack Rust framework; 18x Laravel PHP's throughput in its vendor benchmark, but only about 9% ahead of Rocket on the same test. | C | 🟡 Holds up in part |
| [**wayfind (HTTP path router)**](web-frameworks/swornsystems-wayfind.md) | Radix-tree HTTP path router with inline and multi-segment wildcards; its own benchmarks show it beating matchit by about 1.3x, matchit's show the reverse. | C | 🟡 Holds up in part |
| [**zap (minihttp-based web framework)**](web-frameworks/oltdaniel-zap.md) | Tiny 2017 web framework on tokio-minihttp that served 2.96x Iron's hello-world requests per second; abandoned along with its tokio-proto base. | C | 🟡 Holds up in part |
| [**water_http**](web-frameworks/hassansharara-water-http.md) | Macro-driven HTTP/1 and HTTP/2 framework claiming 2.3x actix-web's throughput, from rounded local numbers with no setup described. | D | 🟡 Holds up in part |
| [**Rocket 0.5**](web-frameworks/rwf2-rocket.md) | Macro-driven Rust web framework that lists speed as a focus but trails axum 1.4x to 1.8x on ordinary requests in HttpArena and the-benchmarker, and 5x or more in TechEmpower. | A | ❌ Doesn't hold up |
| [**Salvo**](web-frameworks/salvo-rs-salvo.md) | Feature-rich Rust web framework on hyper whose README claims top-tier speed, but it trails axum in three public benchmarks, from 13% to 4.6x behind. | A | ❌ Doesn't hold up |
| [**viz**](web-frameworks/crates-io-crates-viz.md) | Small web framework on hyper and Tokio that benchmarks level with axum, not faster, in TechEmpower and the-benchmarker. | A | ❌ Doesn't hold up |
| [**warp**](web-frameworks/seanmonstar-warp.md) | Filter-based Rust web framework on hyper that promises warp speeds but benchmarks level with axum on the same stack (+3%, +2%) and 2.7x behind on pipelined plaintext. | A | ❌ Doesn't hold up |
| [**Axeon (Express-style web framework, against axum)**](web-frameworks/axeon-rs-axeon.md) | Express-style Rust web framework that beats Express 4-5x but runs 6-10% below axum and actix-web on the same benchmark. | C | ❌ Doesn't hold up |
| [**Direkuta (REST web framework on Hyper)**](web-frameworks/gitlab-com-akibisuto-direkuta.md) | Small REST framework over Hyper 0.12 billed as fast; its own benchmark puts it slightly below raw Hyper and at under half of Actix and Warp. | C | ❌ Doesn't hold up |
| [**gonzales (DFA HTTP router from darpi)**](web-frameworks/rust-darpi-darpi-gonzales.md) | DFA-based HTTP router that edged out matchit in 2021 and is now about 1.7x slower than current matchit. | C | ❌ Doesn't hold up |
| [**routerify (router and middleware for hyper)**](web-frameworks/routerify-routerify.md) | A hyper 0.14 router that matched bare hyper in its own 2021 hello-world benchmark; no axum comparison, and the project stopped before hyper 1.0. | C | ❌ Doesn't hold up |

## [HTTP clients](http-clients/README.md)

**The default:** reqwest.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Warpsock (Rust HTTP/1.1, HTTP/2, HTTP/3 and WebSocket client with Chrome/Firefox wire fingerprints; @postman-cs/warpsock on npm)**](http-clients/jaredboynton-warpsock.md) | A browser-fingerprinting Rust HTTP client that streams 11-18% faster than reqwest with lower first-byte latency on loopback, and matches tokio-tungstenite on WebSocket echo. | A | ✅ Holds up |
| [**httpxr (httpx-compatible HTTP client with a Rust transport)**](http-clients/bmsuisse-httpxr.md) | A port of httpx's API onto a Rust networking, TLS and compression stack, two to three times faster than httpx for sequential requests and much faster under concurrency. | C | ✅ Holds up |
| [**hyper-util (hyper's own client, used directly instead of reqwest)**](http-clients/hyperium-hyper-util.md) | hyper's connection-pooling client without reqwest's layers: 1.4-1.6x the throughput at thousands of concurrent h2c requests on one core, but level with reqwest on sequential requests. | B | 🟡 Holds up in part |
| [**http_tls (Rust BoringSSL browser-impersonating HTTP client for Python)**](http-clients/real-coder-xd-http-tls.md) | Browser-impersonating Rust HTTP client; its 1.2-2.4x over curl_cffi comes from a handful of live-internet requests, and its 21x parse figure is against BeautifulSoup's pure-Python parser. | C | 🟡 Holds up in part |
| [**impit for Node.js (browser-impersonating HTTP client in Rust, against got-scraping and undici)**](http-clients/apify-impit.md) | Apify's reqwest/rustls client that impersonates browser TLS and HTTP/2 fingerprints; faster than got-scraping, slower than plain undici. | C | 🟡 Holds up in part |
| [**Reqsnaked (asyncio HTTP client on reqwest)**](http-clients/deknowny-reqsnaked.md) | Rust reqwest-based asyncio HTTP client measured about 15% faster than aiohttp on ten sequential local requests in 2023; abandoned since. | C | 🟡 Holds up in part |
| [**ureq (blocking HTTP client)**](http-clients/algesten-ureq.md) | Blocking HTTP client with a small dependency tree; no measured speed advantage over reqwest for sequential requests. | B | ❌ Doesn't hold up |

## [Web crawling and scraping frameworks](web-scraping/README.md)

**The default:** Scrapy (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Frostwork (one-pass CSS/XPath extraction for Scrapy)**](web-scraping/scrapy-frostwork.md) | Scrapy project's streaming HTML extractor that answers a page's selectors in one pass without building a tree; 13.9x faster than Parsel per page on a private production corpus. | C | ✅ Holds up |
| [**kumo (async web crawling framework)**](web-scraping/wihlarkop-kumo.md) | Scrapy-style async crawler in Rust: 69x Scrapy and 3x Colly on a 0.08 s mock run, 4-31% faster on a real site, less memory. | A | 🟡 Holds up in part |
| [**servo-fetch (headless page fetcher and extractor on the Servo engine)**](web-scraping/konippi-servo-fetch.md) | Single-binary JS-rendering page fetcher built on Servo; 2.4x to 2.8x faster than Node.js Playwright per fetch, but on par with chrome-headless-shell invoked directly. | A | 🟡 Holds up in part |
| [**Obscura (headless browser engine for scraping and AI agents)**](web-scraping/h4ckf0r0day-obscura.md) | Rust headless browser on V8; 9-16x faster than cold headless Chrome on small test pages, but about 2.5x slower at the median on 98 live sites, with 3x less memory. | C | 🟡 Holds up in part |
| [**MudFish (polite web crawler in Rust with Python bindings)**](web-scraping/mullassery-mudfish.md) | Rust HTTP crawler with robots.txt, per-host rate limits and SSRF guards; claims ~1.3x faster than Scrapy on one live site, with no data published. | D | 🟡 Holds up in part |

## [Protocol Buffers and RPC](protobuf-and-rpc/README.md)

**The default:** prost and tonic.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Rustwire (read or replace one protobuf field without decoding, against prost)**](protobuf-and-rpc/basis-health-rustwire.md) | Reads or swaps single protobuf fields in the encoded bytes: 1.2x faster than prost on tiny messages, 7.7x at 4 KB, 17x for a rewrite. | C | ✅ Holds up |
| [**buffa (protobuf with zero-copy view types)**](protobuf-and-rpc/anthropics-buffa.md) | Pure-Rust protobuf with editions support; about even with prost on owned types, 1.1-2.8x faster decode through zero-copy views. | A | 🟡 Holds up in part |
| [**pajamax (synchronous gRPC server)**](protobuf-and-rpc/wubingzheng-pajamax.md) | Thread-per-connection gRPC server with a gRPC-specific HTTP/2 parser; 3-30% faster than tonic in a third-party run, not the 10x its author cites. | A | 🟡 Holds up in part |
| [**wtx (gRPC server)**](protobuf-and-rpc/c410-f3r-wtx.md) | Collection of web transports with its own HTTP/2 and gRPC stack; beat tonic in its author's grpc_bench run, lost by ~1.8x in the maintainer's. | A | 🟡 Holds up in part |
| [**connectrpc (connect-rust)**](protobuf-and-rpc/connectrpc-connect-rust.md) | ConnectRPC (Connect, gRPC and gRPC-Web) for Rust on hyper and Tower; matches tonic on ordinary RPCs and beats it on decode-heavy messages thanks to buffa's zero-copy protobuf. | C | 🟡 Holds up in part |
| [**drpc (async RPC framework on Tokio)**](protobuf-and-rpc/darkrpc-drpc.md) | Small Tokio RPC framework with a tag-length-value frame and pluggable serde codecs, measured at twice tarpc's sequential call rate in a benchmark that gives tarpc JSON and drpc bincode. | C | 🟡 Holds up in part |
| [**gin-tonic (protobuf with native Rust field types)**](protobuf-and-rpc/codeberg-org-cemoktra-gin-tonic.md) | Protobuf code generator and tonic codec that maps fields straight to your own Rust types; 2.1x faster encode and 1.1x faster decode than prost once prost's type conversions are counted. | C | 🟡 Holds up in part |
| [**quick-protobuf (borrowing protobuf decoder)**](protobuf-and-rpc/tafia-quick-protobuf.md) | Protobuf crate whose generated types borrow strings and bytes from the input; 2018 numbers show faster reads than prost, slower writes. | C | 🟡 Holds up in part |
| [**thriftrs2 (Rust Apache Thrift toolkit for Python)**](protobuf-and-rpc/cherrylemon-thriftrs2.md) | A Rust Thrift codec and RPC stack for Python; its big wins over thriftpy2 come from pure-Python JSON and a TCP_NODELAY difference, and framed binary RPC is about 1.4-1.7x faster. | C | 🟡 Holds up in part |
| [**norpc (in-process microservices over async channels)**](protobuf-and-rpc/akiradeveloper-norpc.md) | Trait-based in-process service framework over async channels; its README measures a no-op request at 9.0 us vs tarpc's 15.5 us (1.7x), billed as about 2x. | D | 🟡 Holds up in part |
| [**grpcio (gRPC-rs, Rust bindings to gRPC's C core)**](protobuf-and-rpc/tikv-grpc-rs.md) | Rust bindings to gRPC's C core; led tonic by up to 1.5x in 2021, but tonic 0.7 matched or beat it in grpc_bench's last wiki run (2022). | A | ❌ Doesn't hold up |
| [**Helix RPC (multi-protocol RPC framework with Go, Rust and Python runtimes, against FastAPI)**](protobuf-and-rpc/helixrpc-helix-rpc.md) | Multi-protocol RPC framework whose 16.8x-over-FastAPI claim benchmarks its Go runtime against one Uvicorn worker; the Rust crate is never measured. | C | ❌ Doesn't hold up |

## [TLS](tls/README.md)

**The default:** native-tls (OpenSSL on Linux, Secure Transport/SChannel elsewhere).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rustls (with the aws-lc-rs provider)**](tls/rustls-rustls.md) | Memory-safe TLS stack that out-handshakes OpenSSL 3.6 by 1.3x to 3.2x and moves 18-27% more TLS 1.3 data on x86_64; bulk transfer is at parity on arm64. | A | ✅ Holds up |
| [**boring (BoringSSL bindings)**](tls/cloudflare-boring.md) | rust-openssl-style bindings to BoringSSL, which beats OpenSSL 3.6 by 1.3-2.1x on ECDSA handshakes and resumption but is 24-31% slower on RSA server handshakes. | B | 🟡 Holds up in part |

## [Logging and tracing](logging-and-tracing/README.md)

**The default:** tracing with tracing-subscriber, or log with env_logger.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**low-latency-log (async logger, against fast_log, ftlog, spdlog-rs and C++ Quill)**](logging-and-tracing/wang-lp-low-latency-log.md) | Async Rust logger with a 58 ns median call and 4.6M msgs/s, 4-6x lower latency than fast_log, ftlog and spdlog-rs; Quill is still faster. | A | ✅ Holds up |
| [**InqJet (low-latency logging, against tracing)**](logging-and-tracing/abso1ut3zer0-inqjet.md) | Logging macros that copy raw arguments into a ring buffer and format on a background thread: 3-20x lower per-call latency than tracing's non-blocking appender. | C | ✅ Holds up |
| [**json-subscriber (JSON layer for tracing)**](logging-and-tracing/mladedav-json-subscriber.md) | Drop-in JSON logging layer for tracing; in its own Criterion runs spans and events cost 48%-89% less time than tracing-subscriber's JSON formatter. | C | ✅ Holds up |
| [**LogXide (stdlib-compatible Python logging with Rust handlers)**](logging-and-tracing/indosaram-logxide.md) | A drop-in replacement for Python's logging whose Rust file handlers write records about 5-14x faster than the stdlib's, falling back to stdlib behaviour for features it does not replicate. | C | ✅ Holds up |
| [**fast_log (asynchronous log backend)**](logging-and-tracing/rbatis-fast-log.md) | Channel-based log-crate backend; its 'extreme speed' has no baseline, and an independent run puts it 2.8x ahead of tracing's non_blocking writer on average with large stalls. | A | 🟡 Holds up in part |
| [**fastrace (formerly minitrace)**](logging-and-tracing/fast-fastrace.md) | Span-based tracing library whose '100x faster than tracing' comes from 2022 runs on the slowest of four VMs; elsewhere 29-36x at 100 spans and about 5x for one span. | A | 🟡 Holds up in part |
| [**spdlog-rs**](logging-and-tracing/spriteovo-spdlog-rs.md) | spdlog-style logger whose 12x lead over tracing for file logging is buffered vs unbuffered writes; async to async it is 2.9x, and slower with logging off. | A | 🟡 Holds up in part |
| [**ticklog (deferred binary logging)**](logging-and-tracing/tensorbinge-ticklog.md) | Deferred binary logger for hot paths; 39-50x lower per-call latency than env_logger in its own benchmark, by moving formatting to a background thread. | A | 🟡 Holds up in part |
| [**ftlog (asynchronous log backend)**](logging-and-tracing/nonconvextech-ftlog.md) | Asynchronous log-crate backend that hands records to a logger thread; its 'few times faster' than env_logger times only the hand-off, and is 1.15-1.43x against a buffered env_logger on EPYC. | B | 🟡 Holds up in part |
| [**slog (structured logging, with the slog-async drain)**](logging-and-tracing/slog-rs-slog.md) | Structured logging built from composable drains; 1.4-1.9x faster per call than tracing's fmt subscriber on a Xeon, but slower than env_logger. | B | 🟡 Holds up in part |
| [**fastlogging-rs (multi-language logging core)**](logging-and-tracing/brmmm3-fastlogging-rs.md) | Rust logging core with Python, Java, Go and C bindings; about 8-12x faster than Python logging to files per its README, not the 147-207x of its launch post. | C | 🟡 Holds up in part |
| [**FlashLog (async logger, against tracing, slog, fern, ftlog and fast_log)**](logging-and-tracing/junbeoml22-flashlog.md) | Lazy async logger with 30-40 ns caller-side cost; its 100x lead over tracing is against a synchronous file writer. | C | 🟡 Holds up in part |
| [**quicklog (deferred-formatting logger)**](logging-and-tracing/ghpr-asia-quicklog.md) | Single-threaded logger that defers formatting and I/O to flush!(), cutting call-site latency to about 100 ns where formatting tracing takes about 22 µs. | C | 🟡 Holds up in part |
| [**log_nonblock**](logging-and-tracing/ovr-log-nonblock.md) | log facade backend that hands records to a writer thread, so the caller returns 12x sooner than with simple_logger, though total output time is only about 1.5x better. | D | 🟡 Holds up in part |
| [**pino-rs (Rust pino-compatible logger with Node.js bindings, against pino)**](logging-and-tracing/darwin808-pino-rs.md) | Rust reimplementation of pino with Node.js bindings whose 'faster than pino.js' headline is contradicted by its own with-fields result and by the repository's benchmark page, which has it 2.4x slower. | C | ❌ Doesn't hold up |
| [**rlg (near-lock-free structured logging)**](logging-and-tracing/sebastienrousseau-rlg.md) | Structured logger that enqueues records into a 65,536-slot ring buffer for a flusher thread; costs the caller about what tracing::info! does. | C | ❌ Doesn't hold up |
| [**rust-loguru**](logging-and-tracing/j-raghavan-rust-loguru.md) | Loguru-style logging API for Rust; its speed lead over log and tracing comes from benchmarking a handler that discards records unformatted. | C | ❌ Doesn't hold up |

## [WebSockets](websockets/README.md)

**The default:** tokio-tungstenite.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Ripple (Pusher-protocol WebSocket server)**](websockets/madisoheib-ripple.md) | Pusher-compatible WebSocket server in Rust: p99 32 ms against 254 ms for Laravel Reverb at 50k deliveries/s, with 40% less memory. | A | ✅ Holds up |
| [**fastwebsockets (Deno's frame-level WebSocket library)**](websockets/denoland-fastwebsockets.md) | Frame-level WebSocket library from Deno: 1.4x tokio-tungstenite's echo rate with one message in flight, but 2.3-2.8x slower when replies are pipelined. | B | 🟡 Holds up in part |
| [**sockudo-ws**](websockets/sockudo-sockudo-ws.md) | WebSocket library from the Sockudo server; its README's 3.4x lead over tokio-tungstenite comes from an unpublished in-memory run against tokio-tungstenite 0.18. | B | 🟡 Holds up in part |
| [**web-socket (WebSocket protocol for client and server)**](websockets/nurmohammed840-websocket-rs.md) | Small WebSocket framing crate; one in-memory run of 100,000 tiny messages put it 3x ahead of tokio-tungstenite, unmaintained since 2024. | B | 🟡 Holds up in part |
| [**webrockets (Rust WebSocket server for Python and Django)**](websockets/plomp4-webrockets.md) | A WebSocket server for Python built on axum and fastwebsockets that echoes up to 14x more messages than a single Django Channels/Daphne process and accepts connection bursts far faster. | C | 🟡 Holds up in part |
| [**yawc (Yet Another WebSocket Crate)**](websockets/infinitefield-yawc.md) | WebSocket library with compression and HTTP/2 support; 1.25-1.41x tokio-tungstenite's throughput in its authors' run, with tuned buffers and batched replies. | C | 🟡 Holds up in part |

## [Reliable UDP transports (RakNet, KCP, ENet)](reliable-udp/README.md)

**The default:** TCP through Tokio, or QUIC (quinn); the C KCP library for game traffic.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rust-raknet (RakNet reliable UDP for Tokio, against TCP, C KCP and quic-go)**](reliable-udp/b23r0-rust-raknet.md) | RakNet reliable UDP in Rust: far ahead of TCP and quic-go under packet loss and ahead of C KCP on one link, but TCP wins clean many-connection runs. | C | 🟡 Holds up in part |
| [**shoop (scp-like file transfer over UDT)**](reliable-udp/mcginty-shoop.md) | scp-style transfer tool that bootstraps over SSH and moves data over UDT; one README run is about 1.7x faster than scp. | D | 🟡 Holds up in part |

## [Message brokers and MQTT](message-brokers/README.md)

**The default:** Mosquitto or EMQX for MQTT; Apache Kafka for logs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Apache Iggy (message streaming server)**](message-brokers/apache-iggy.md) | Rust, io_uring, thread-per-core log streaming server; a VeloDB/LaserData run measured about 3x Kafka's throughput and a 2.5 ms vs ~40 ms p99 on one tuned node. | C | 🟡 Holds up in part |
| [**ChasquiMQ (Rust Redis Streams job queue with Node.js and Python bindings)**](message-brokers/jotarios-chasquimq.md) | Rust Redis Streams job queue that enqueues about 3.5x faster than BullMQ; consumption with Python handlers is roughly BullMQ's speed. | C | 🟡 Holds up in part |
| [**Fluvio (distributed streaming engine)**](message-brokers/fluvio-community-fluvio.md) | Rust streaming engine with WebAssembly stream processing; its vendor measured 1.5x Kafka's producer throughput and far lower P99, against an untuned single-node Kafka. | C | 🟡 Holds up in part |
| [**krabka (Kafka-compatible broker, formerly Crabka)**](message-brokers/krabka-io-krabka-broker.md) | Kafka-wire-compatible broker with its own KRaft quorum; its authors measure 131% of Apache Kafka 4.3.1's median max-rate throughput on one VM, with most of the gain on 100-byte messages. | C | 🟡 Holds up in part |
| [**RocketMQ-Rust (broker and gRPC proxy)**](message-brokers/mxsm-rocketmq-rust.md) | Rust reimplementation of Apache RocketMQ; matched or beat the Java broker in 23 of 26 cloud workloads, mostly by 1.0-1.7x, slower on replicated async sends. | C | 🟡 Holds up in part |
| [**RustKafka (Kafka-compatible broker)**](message-brokers/yuhuotech-rustkafka.md) | Very new Kafka-protocol broker in safe Rust; its author's single-VM run puts it 2% to 48% ahead of Kafka 4.4.0 on producer throughput and 4x on a cold read. | C | 🟡 Holds up in part |
| [**flashQ (job queue server with a BullMQ-style API)**](message-brokers/egeominotti-flashq.md) | A Rust job-queue server with a BullMQ-like API; claims 4-58x BullMQ's throughput, but its three published headline numbers disagree and the harness was deleted. | D | 🟡 Holds up in part |
| [**rumqttd (MQTT broker)**](message-brokers/bytebeamio-rumqtt-rumqttd.md) | Embeddable MQTT broker in Rust; its only published comparison is from 2017, for an earlier codebase, and shows it level with Mosquitto. | C | ❌ Doesn't hold up |

## [HTTP, DNS and wire-protocol parsing](protocol-parsing/README.md)

**The default:** httparse for HTTP/1 heads, h2's built-in HPACK, hickory-proto for DNS messages.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**h11r (Sans-I/O HTTP/1.1 protocol library for Python, h11-style, in Rust)**](protocol-parsing/cnzakii-h11r.md) | A typed Sans-I/O HTTP/1.1 library for Python whose protocol work is 14-19x faster than h11 in requests per second. | A | ✅ Holds up |
| [**mail-parser (RFC 5322 and MIME e-mail parser)**](protocol-parsing/stalwartlabs-mail-parser.md) | Stalwart's zero-copy MIME parser: about 3x mailparse's throughput in its September 2026 benchmark, and 9x to 31x the C libraries GMime, VMime, libEtPan! and Dovecot. | A | ✅ Holds up |
| [**lorawan (lora-rs LoRaWAN frame encoding, formerly lorawan-encoding)**](protocol-parsing/lora-rs-lora-rs.md) | Zero-allocation LoRaWAN frame parser that reads, MIC-checks and decrypts an uplink 3x to 5.6x faster than ChirpStack's lrwn. | C | ✅ Holds up |
| [**rs1090 (Mode S / ADS-B decoder, with Python bindings)**](protocol-parsing/xoolive-jet1090-rs1090.md) | Mode S/ADS-B decoder: 2.2x Cython pyModeS on one core from Python, 21x pure-Python pyModeS with all cores in Rust. | C | ✅ Holds up |
| [**sse-core (Server-Sent Events parser)**](protocol-parsing/pizzasbear-sse-rs.md) | Resumable state-machine parser for Server-Sent Events; 4x to 246x eventsource-stream's throughput and far less sensitive to fragmented reads. | C | ✅ Holds up |
| [**tldextract-rs (tldextract crate, registered-domain extraction)**](protocol-parsing/dovahcrow-tldextract-rs.md) | Rust port of Python's tldextract; an independent user cut a day-long Python job to 33 minutes, though a hand-tuned extractor was about 8x faster again. | B | 🟡 Holds up in part |
| [**mailrs (Rust mail-server suite and its standalone RFC 5322, iCalendar, SMTP and IMAP parser crates)**](protocol-parsing/goliajp-mailrs.md) | Rust mail-protocol parsers: 4x libical on iCalendar and up to 12.5x smtp-codec, but '31x Go net/mail' compares a lazy scan with a full parse. | C | 🟡 Holds up in part |
| [**verilith-dns (Verus-verified DNS message parser and serializer)**](protocol-parsing/crates-io-crates-verilith-dns.md) | A formally verified DNS message parser and serializer whose own benchmark reads messages 2.9x to 4.9x and writes them 4.6x to 5x faster than hickory-proto. | C | 🟡 Holds up in part |
| [**verilith-hpack (Verus-verified HPACK encoder and decoder)**](protocol-parsing/crates-io-crates-verilith-hpack.md) | A formally verified HPACK codec whose encoder is about 3x faster than h2's on warm connections in its own benchmark, but which hyper and reqwest users cannot plug in. | C | 🟡 Holds up in part |
| [**verilith-http (Verus-verified HTTP/1.1 parser)**](protocol-parsing/crates-io-crates-verilith-http.md) | A formally verified HTTP/1.1 head parser whose own table has it 1.3x to 1.8x faster than httparse through its native API, but not through the httparse-compatible API hyper would use. | C | 🟡 Holds up in part |
| [**xtce-rs (XTCE spacecraft telemetry decoder)**](protocol-parsing/rustspacelab-xtce-rs.md) | Rust XTCE loader and CCSDS packet decoder; 10-100x faster than the Python space_packet_parser depending on which of its published tables you read. | C | 🟡 Holds up in part |
| [**psl2 (Public Suffix List lookups)**](protocol-parsing/karpeleslab-psl2.md) | A Public Suffix List crate using a data trie instead of generated code; its own benchmark shows lookups 3-6x slower than the psl crate, traded for unmeasured build-time savings. | C | ❌ Doesn't hold up |
| [**thhp (Totemo-Hayai HTTP/1 parser)**](protocol-parsing/kei10in-thhp.md) | A 2018 HTTP/1 head parser whose README shows it level with httparse in a default build and ahead only when SSE4.2 is forced at compile time. | C | ❌ Doesn't hold up |

## [IP geolocation lookups (MaxMind DB)](ip-geolocation/README.md)

**The default:** maxminddb crate (oschwald/maxminddb-rust).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**geoip2 (MaxMind DB reader)**](ip-geolocation/incsw-geoip2-rs.md) | Borrowing MaxMind DB reader that decodes GeoIP2 records 7-9% faster than maxminddb by default and up to 1.9x faster with unchecked UTF-8. | A | ✅ Holds up |

## [Packet parsing, capture and eBPF](packet-processing/README.md)

**The default:** pnet_packet for packet headers, libpcap through the pcap crate for capture, libbpf (C or libbpf-rs) for eBPF.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**dpdk-stdlib-udp (DPDK kernel-bypass drop-in for std::net::UdpSocket)**](packet-processing/gspivey-dpdk-stdlib-rust.md) | std::net-compatible UdpSocket over DPDK kernel bypass: about 2x the kernel socket's receive rate at 700K PPS on an AWS c5n with near-zero drops at 350K. | C | ✅ Holds up |
| [**RBFRT (Rust Barefoot Runtime control-plane library for Intel Tofino)**](packet-processing/uni-tue-kn-rbfrt.md) | Rust control-plane library for Intel Tofino P4 switches; 21-52% faster single-entry table inserts than the SDE's Python library, much more with its batch API. | C | ✅ Holds up |
| [**packet_parser (Ethernet-to-application packet parser)**](packet-processing/akmot9-packet-parser.md) | Zero-copy parser from Ethernet up to the application layer; far faster than etherparse's PacketHeaders, but pnet_packet's views still decode layers 2-4 in about half the time. | A | 🟡 Holds up in part |
| [**Sniffnet (PCAP import)**](packet-processing/gyulyvgc-sniffnet.md) | A Rust network-monitoring GUI that imported a 1.6 GB PCAP in about 25 s against Wireshark's 55 s in one run on an old MacBook Air. | C | 🟡 Holds up in part |
| [**syncookied (netmap SYN-cookie responder)**](packet-processing/ltd-beget-syncookied.md) | Kernel-bypass (netmap) box that answers SYN floods with the protected server's own SYN cookies; 12.65 Mpps on 12 cores in 2016, about twice the cited kernel rate, now unmaintained. | D | 🟡 Holds up in part |
| [**Aya (pure-Rust eBPF library)**](packet-processing/aya-rs-aya.md) | Pure-Rust eBPF library with no libbpf or C toolchain; an independent study found it at parity with libbpf at best, not faster. | B | ❌ Doesn't hold up |

## [VPNs and tunnels](vpns-and-tunnels/README.md)

**The default:** Kernel WireGuard (wireguard-go where kernel modules can't be loaded) for VPNs, frp for reverse tunnels.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Gnirehtet relay server (Rust rewrite of the Java reverse-tethering relay)**](vpns-and-tunnels/genymobile-gnirehtet.md) | Genymobile's reverse-tethering relay rewritten from Java to Rust: same throughput with 4x less CPU time and under 3 MB of memory instead of 86 MB. | C | ✅ Holds up |
| [**Phantun (UDP over fake-TCP obfuscator)**](vpns-and-tunnels/dndx-phantun.md) | Rust UDP-over-fake-TCP obfuscator that delivered 1.7-3.1x udp2raw's throughput in its author's 2022 AWS test, using more cores to do it. | C | ✅ Holds up |
| [**Rusty Penguin (TCP/UDP tunnel over WebSocket)**](vpns-and-tunnels/myzhang1029-penguin-rs.md) | Rust rewrite of the chisel WebSocket tunnel that pushed 29.2 Gbit/s over loopback against chisel's 6.07 (15.4 vs 5.00 with TLS) in the author's iperf3 test. | C | ✅ Holds up |
| [**slipstream-rust (QUIC-over-DNS tunnel, Rust rewrite)**](vpns-and-tunnels/mygod-slipstream-rust.md) | Rust rewrite of the slipstream QUIC-over-DNS tunnel; on loopback it moved 10 MiB upstream 1.6x faster than the C original and 5x faster than dnstt, before being deprecated. | C | ✅ Holds up |
| [**tun-rs (TUN/TAP interfaces)**](vpns-and-tunnels/tun-rs-tun-rs.md) | Cross-platform TUN/TAP library with Linux GSO/GRO offload; 1.04x to 1.51x faster than a matched Go forwarder; the 2.3x pits its dual-threaded mode against single-threaded Go. | A | 🟡 Holds up in part |
| [**rathole (NAT-traversal reverse tunnel)**](vpns-and-tunnels/rathole-org-rathole.md) | Rust frp alternative for exposing services behind NAT; its 2021 loopback test beat frp 0.38 4.4x on TCP, a 2025 third-party run 1.8x, both CPU-bound. | B | 🟡 Holds up in part |
| [**BoringTun (Cloudflare's userspace WireGuard)**](vpns-and-tunnels/cloudflare-boringtun.md) | Cloudflare's Rust userspace WireGuard; it never published speed numbers, and the one independent iperf3 test put it at half of wireguard-go's throughput. | B | ❌ Doesn't hold up |

## [DNS, time and routing daemons](network-daemons/README.md)

**The default:** BIND or Unbound for DNS; chrony for NTP; BIRD or FRRouting for BGP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Prns (personal-rns: a Rust reimplementation of the Reticulum network stack, no_std core, with TypeScript and other SDKs)**](network-daemons/kenakafrosty-prns.md) | A Rust reimplementation of Reticulum that moves a median 9.6x (1.0-110x) the throughput of stock Python RNS 1.5.4 across 30 published loopback comparisons. | A | ✅ Holds up |
| [**rDNS (rdns-server, caching DNS resolver and authoritative server)**](network-daemons/zerosandonesllc-rdns.md) | Rust DNS server whose own benchmark puts it level with multi-threaded Unbound on cached queries, not faster, with Unbound ahead on latency. | C | ✅ Holds up |
| [**Rustyfin (Jellyfin-compatible media server)**](network-daemons/mensonones-rustyfin.md) | Rust media server speaking the Jellyfin API; starts in 0.6 s vs 6.0 s and idles at 11 MiB vs 391 MiB against Jellyfin 12.4 in the same container. | C | ✅ Holds up |
| [**rsntp (multi-threaded NTP server front end)**](network-daemons/mlichvar-rsntp.md) | Experimental multi-threaded NTP server front end that, in a chart from chrony's own maintainer, keeps answering at higher request rates than chronyd before dropping packets. | D | ✅ Holds up |
| [**LXMF-rs / Fabric (Reticulum and LXMF in Rust)**](network-daemons/freetakteam-lxmf-rs.md) | Rust implementation of the Reticulum stack and LXMF messaging, interoperable with the Python reference; about 2-2.7x faster on matched LXMF message work after retracting a 2,700-35,000x headline. | A | 🟡 Holds up in part |
| [**RustyBGP (multi-threaded BGP daemon)**](network-daemons/osrg-rustybgp.md) | Multi-threaded Rust BGP daemon that converged full tables from 100 neighbors over 5x faster than BIRD or FRRouting in an independent 2021 test, but lost in that tester's smaller or earlier runs. | B | 🟡 Holds up in part |
| [**Numa (recursive DNS resolver)**](network-daemons/razvandimescu-numa.md) | A single-binary DNS resolver with ad blocking, local names, DoH/DoT and recursive DNSSEC; on its author's cold benchmark it beats Unbound's p99 (538 vs 748 ms) but loses the median by about 4%. | C | 🟡 Holds up in part |

## [Embedded TCP/IP stacks](embedded-tcp-ip/README.md)

**The default:** lwIP (C), usually under FreeRTOS or ESP-IDF.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**smoltcp (no_std TCP/IP stack, against lwIP on microcontrollers)**](embedded-tcp-ip/smoltcp-rs-smoltcp.md) | no_std, heap-free TCP/IP stack; used 4.4x less networking RAM than lwIP in one MCU firmware study but 73 KiB more static RAM in an ESP-IDF port. | B | 🟡 Holds up in part |
| [**esp-smoltcp (smoltcp as an ESP-IDF component with an lwIP socket shim)**](embedded-tcp-ip/datanoisetv-esp-smoltcp.md) | Swaps ESP-IDF's lwIP for Rust smoltcp behind the BSD-socket API; reached 91 Mbit/s on 100 Mbit Ethernet but uses more flash and static RAM, and lwIP wasn't measured alongside. | C | 🟡 Holds up in part |

## [Identity and directory servers](identity-and-auth/README.md)

**The default:** OpenLDAP, FreeIPA or Keycloak.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Kanidm (identity management server)**](identity-and-auth/kanidm-kanidm.md) | Identity management server (read-only LDAP, OAuth2/OIDC, RADIUS, Unix logins) whose README claims 3x faster searches and 5x faster writes than FreeIPA, from an unpublished 2023 test. | D | 🟡 Holds up in part |

## [Authorization policy engines](policy-engines/README.md)

**The default:** Open Policy Agent (OPA, Go) for Rego; the Cedar Rust engine for Cedar policies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**datalogic-rs (JSONLogic rule engine)**](policy-engines/goplasmatic-datalogic-rs.md) | A JSONLogic engine that compiles rules to opcodes and runs them in an arena; 28x faster than jsonlogic-rs and 84x faster than json-logic-js in its benchmark. | A | ✅ Holds up |
| [**Cedar (authorization policy language and Rust evaluation engine)**](policy-engines/cedar-policy-cedar.md) | Rust authorization engine for the Cedar policy language; 29-35x faster median decisions than OpenFGA and 43-81x faster than OPA's Rego in its 2024 paper, with flat scaling. | C | ✅ Holds up |
| [**Regorus (Rego policy engine)**](policy-engines/microsoft-regorus.md) | Microsoft's embeddable Rego interpreter; about 10x faster than the OPA CLI on a one-shot policy evaluation, and 1.35x-2.15x Cedar on Cedar's own benchmarks via its bytecode VM. | C | 🟡 Holds up in part |

## [Peer-to-peer networking](peer-to-peer/README.md)

**The default:** rust-libp2p.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**litep2p (libp2p-compatible networking library, Polkadot's network backend)**](peer-to-peer/paritytech-litep2p.md) | A libp2p-compatible P2P stack that runs Polkadot's networking on about half the CPU of rust-libp2p and warp-syncs a node about a third faster. | C | ✅ Holds up |
| [**TorrentNG (self-hosted BitTorrent manager with its own Rust engine)**](peer-to-peer/snapetech-org-torrentng.md) | Self-hosted torrent manager with a native Rust engine; its own seeding test shows it using 2x-3.7x the CPU per GiB of qBittorrent, Transmission and rTorrent. | C | ❌ Doesn't hold up |

## [BitTorrent trackers](bittorrent-trackers/README.md)

**The default:** opentracker (C).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**aquatic (aquatic_udp BitTorrent tracker)**](bittorrent-trackers/greatest-ape-aquatic.md) | Multithreaded in-memory BitTorrent tracker (UDP, HTTP, WebTorrent); aquatic_udp serves 1.24-1.37x opentracker's request rate on 16 cores in its author's load test. | A | ✅ Holds up |

## [Game servers](game-servers/README.md)

**The default:** Paper (Java) for Minecraft.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Pumpkin (Minecraft Java Edition server in Rust)**](game-servers/pumpkin-mc-pumpkin.md) | Minecraft Java server in Rust that starts in ~10 ms and idles at 60 MiB; its own harness shows 2-5x lower tick time than Paper, though it lacks some vanilla mechanics. | A | 🟡 Holds up in part |

## [GraphQL servers, parsers and federation routers](graphql/README.md)

**The default:** async-graphql for servers, graphql-parser for parsing, Apollo Router or @apollo/gateway for federation.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**graphql_query (arena-allocated GraphQL query-language parser, printer and validator)**](graphql/stellatehq-graphql-query.md) | A GraphQL query-language parser for gateways and proxies that parses about 8.7x faster than graphql-parser on the kitchen-sink query, from first-party M1 numbers. | B | ✅ Holds up |
| [**Hive Router (The Guild's Rust GraphQL federation router)**](graphql/graphql-hive-router.md) | MIT-licensed Rust federation router that served about 4.3-4.8x Apollo Router's requests per second in both The Guild's and ChilliCream's 2026 benchmarks. | B | ✅ Holds up |
| [**hive-federation-composition / @graphql-hive/federation-composition (Rust port of The Guild's Apollo Federation composition, against the TypeScript original)**](graphql/graphql-hive-federation-composition-rs.md) | The Guild's Rust port of its Apollo Federation composition library: same supergraph byte for byte, about 9.75x faster than the TypeScript original on its test-suite compositions. | C | ✅ Holds up |
| [**Apollo Router (GraphOS Router, Rust federation gateway)**](graphql/apollographql-router.md) | Apollo's Rust federation gateway: claimed 8-10x the Node Apollo Gateway, measured 1.7-3.9x by other vendors in 2026. | B | 🟡 Holds up in part |
| [**Grafbase Gateway (Rust GraphQL federation gateway)**](graphql/grafbase-grafbase.md) | Rust federation gateway measured at 3-4.6x Apollo Router's throughput by other vendors, now in maintenance mode after The Guild acquired Grafbase. | B | 🟡 Holds up in part |
| [**Tailcall (configuration-driven GraphQL runtime in Rust)**](graphql/tailcallhq-tailcall.md) | A Rust GraphQL runtime whose own benchmark shows it 21x faster than async-graphql, mostly through upstream request deduplication the async-graphql server lacked; the project is gone. | C | 🟡 Holds up in part |
| [**artemis-normalized-cache (normalized GraphQL cache for the artemis client)**](graphql/wingertge-artemis.md) | Rust GraphQL normalized cache whose '5x faster than urql' was walked back by its author to 1.5x reads and 0.35-0.7x writes. | D | ❌ Doesn't hold up |

## [Metrics](metrics/README.md)

**The default:** The prometheus crate (tikv's rust-prometheus), or metrics with metrics-exporter-prometheus.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastmetrics (OpenMetrics/Prometheus client)**](metrics/koushiro-fastmetrics.md) | OpenMetrics/Prometheus client that encodes scrapes 3.3x faster than the prometheus crate and 1.8x faster than prometheus-client in its own benchmark; updates tie. | A | ✅ Holds up |
| [**opentelemetry-prometheus-text-exporter**](metrics/sandhose-opentelemetry-prometheus-text-exporter.md) | OpenTelemetry metrics exporter that writes Prometheus text directly; 2.5x faster than opentelemetry-prometheus on 500 counter series in its one published run. | C | ✅ Holds up |
| [**measured (typed Prometheus metrics)**](metrics/conradludgate-measured.md) | Typed Prometheus metrics with integer-encoded labels; labelled updates 2-3x faster than prometheus and prometheus-client single-threaded, up to 31x under contention. | A | 🟡 Holds up in part |

## [HTML templates](templates/README.md)

**The default:** Tera or Handlebars (templates parsed at runtime).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**twig-rs (Twig templates in Rust)**](templates/nercury-twig-rs.md) | Rust implementation of PHP's Twig that renders byte-identical output; compiles templates about 11x faster than PHP Twig and renders most templates 1.2-4.7x faster, filters and empty loops excepted. | A | ✅ Holds up |
| [**hypertext (type-checked maud!/rsx! HTML macros)**](templates/vidhanio-hypertext.md) | Compile-time type-checked HTML macros (maud! and rsx! syntax); 16x-37x faster than Tera in the askama suite, mid-pack among compiled engines. | B | ✅ Holds up |
| [**maud (html! macro templates)**](templates/lambda-fairy-maud.md) | HTML templates written as a Rust macro DSL; renders 13.5x-31x faster than Tera in an independent suite, though mid-pack among compiled engines. | B | ✅ Holds up |
| [**sailfish (compiled EJS-style templates)**](templates/rust-sailfish-sailfish.md) | Compiled EJS-style template engine; renders 36x (big table) to 51x (small page) faster than Tera in an independent 17-engine suite, fastest or second fastest of them all. | B | ✅ Holds up |
| [**Django Rusty Templates (Agentic) (Rust implementation of the Django template language)**](templates/jefftriplett-django-rusty-templates-agentic.md) | A Rust implementation of Django's template language, swapped in as a TEMPLATES backend, that renders typical pages about 7x and filter-heavy tables about 13x faster than Django. | C | ✅ Holds up |
| [**djust (LiveView-style Django framework with a Rust template engine)**](templates/djust-org-djust.md) | A Django framework whose Rust template backend renders variable- and filter-heavy Django templates 7-11x faster, usable for ordinary views too. | C | ✅ Holds up |
| [**upon (template engine)**](templates/rossmacarthur-upon.md) | Small runtime template engine with configurable delimiters; renders about 3.5x faster than Tera and 9x faster than Handlebars in its criterion plots. | D | ✅ Holds up |
| [**Proa (compiled SSR components)**](templates/proa-labs-proa.md) | A Rust web framework whose components compile to straight-line HTML writers; its maker's suite has it 13x to 58x ahead of MiniJinja and 47x to 91x ahead of React, but 1.1x to 4x ahead of Askama. | A | 🟡 Holds up in part |
| [**askama (compiled Jinja templates)**](templates/askama-rs-askama.md) | Jinja-syntax templates compiled to Rust at build time; 16x-35x faster than Tera in its maintainers' suite and 5x in MiniJinja's, but not the fastest compiled engine. | B | 🟡 Holds up in part |
| [**markup.rs (define! macro templates)**](templates/utkarshkukreti-markup-rs.md) | Haml-style templates compiled by a Rust macro, with no unsafe code; 16x-33x faster than Tera, but no longer the second-fastest engine its README claims. | B | 🟡 Holds up in part |
| [**MiniJinja (runtime Jinja2 engine)**](templates/mitsuhiko-minijinja.md) | Runtime Jinja2 engine with few dependencies; renders small pages 1.45x-1.8x faster than Tera and parses templates 15x faster, but is level with Tera on large loops. | B | 🟡 Holds up in part |
| [**MRML (MJML email renderer in Rust)**](templates/jdrouet-mrml.md) | A Rust reimplementation of the MJML email markup renderer; its README times the CLI at 3.48 ms against 606.59 ms for Node's mjml, a gap mostly due to Node startup. | B | 🟡 Holds up in part |
| [**mjmx (Rust port of MJML email rendering, against mjml 5.4.0 and 4.18.0 on Node and the mrml Rust port)**](templates/mjmx-rs-mjmx.md) | A Rust MJML renderer reproducing mjml 5.4.0 byte for byte, ~32x faster than mjml in-process natively; the npm build today is WebAssembly and the project is pre-production. | C | 🟡 Holds up in part |
| [**StaticWeaver (templating engine, against Tera, MiniJinja and Askama)**](templates/sebastienrousseau-staticweaver.md) | Templating engine billed as 'fast' and 'Tera-tier' that its own benchmarks show slower than Tera on 6 of 7 workloads. | C | ❌ Doesn't hold up |

## [Proxies, load balancers and web servers](proxies/README.md)

**The default:** NGINX or HAProxy (Envoy for service-mesh sidecars).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**linkerd2-proxy (Linkerd's sidecar proxy)**](proxies/linkerd-linkerd2-proxy.md) | Linkerd's Rust sidecar proxy; adds a fraction of the latency, CPU and memory of Istio's Envoy sidecar, though sidecarless Istio Ambient beat it in an independent test. | B | ✅ Holds up |
| [**ztunnel (Istio ambient mode's node proxy)**](proxies/istio-ztunnel.md) | Istio's Rust per-node mTLS proxy; ambient mode added a twelfth of the Envoy sidecars' p99 latency in an independent test, but it only handles L4. | B | ✅ Holds up |
| [**Lorica (Pingora-based reverse proxy, layer-4 streams)**](proxies/rwx-g-lorica.md) | A dashboard-driven reverse proxy on Cloudflare's Pingora whose new TCP/UDP stream proxying measures at parity with nginx's stream module, within 3% on throughput and with less memory per UDP session. | C | ✅ Holds up |
| [**MediaFlow Proxy Light (Rust rewrite of the MediaFlow streaming proxy)**](proxies/mhdzumair-mediaflow-proxy-light.md) | Rust drop-in for the Python MediaFlow streaming proxy; 1.3-4x the throughput at a seventh of the memory in its author's nginx-upstream benchmark. | C | ✅ Holds up |
| [**rws (rust-web-server: static files, reverse proxy, automatic HTTPS)**](proxies/bohdaq-rust-web-server.md) | Single-binary Rust web server and reverse proxy that served 2.6x to 5.2x Caddy's requests per second in its own CI benchmark, roughly matching nginx. | C | ✅ Holds up |
| [**Ferron 3 (web server and reverse proxy)**](proxies/ferronweb-ferron.md) | Rust web server whose own benchmarks show 1.5x NGINX on tiny files and cached pages, while its chart data has NGINX 1.8x faster as a reverse proxy. | A | 🟡 Holds up in part |
| [**meow-rs (Rust implementation of the mihomo / Clash Meta proxy kernel)**](proxies/meow-rs-meow-rs.md) | Rust rewrite of the mihomo (Clash Meta) proxy kernel; 7x smaller binary and 3x less RSS than Go mihomo, better tail latency and DNS QPS, throughput at parity or 11% behind. | A | 🟡 Holds up in part |
| [**Pingora (Cloudflare's proxy framework)**](proxies/cloudflare-pingora.md) | Cloudflare's Rust proxy framework; cut CPU 70% vs its NGINX/Lua service, but a third-party one-core test puts it at 0.62x stock NGINX on plain HTTP/1.1. | A | 🟡 Holds up in part |
| [**Aralez (Pingora-based reverse proxy)**](proxies/sadoyan-aralez.md) | Pingora-based Rust reverse proxy whose README chart beats NGINX, while its own fuller benchmark has NGINX ahead 1.7-1.9x until NGINX starts failing. | C | 🟡 Holds up in part |
| [**binserve (static web server)**](proxies/mufeedvh-binserve.md) | Rust static web server that tied tuned NGINX and beat untuned NGINX 1.7x in its author's 2022 laptop wrk run. | C | 🟡 Holds up in part |
| [**Cblt (static file server and reverse proxy, against Nginx)**](proxies/evgenyigumnov-cblt.md) | Tokio web server whose '10x faster than Nginx' is one ApacheBench run in Docker on Windows; on a 5 MB file it ties Nginx. | C | 🟡 Holds up in part |
| [**Condure (Pushpin's connection manager)**](proxies/fanout-condure.md) | Rust connection manager that replaced Mongrel2 in Pushpin and cut production CPU use by a reported 90%; now archived and merged into Pushpin. | C | 🟡 Holds up in part |
| [**Rivet Guard (gateway, against Traefik)**](proxies/rivet-gg-rivet-guard.md) | Rivet's Rust gateway that replaced Traefik; its 2,000x is how fast new routes go live, gained by lazy lookups instead of config polling. | C | 🟡 Holds up in part |
| [**tokio-splice (splice(2) bidirectional copy)**](proxies/hanaasagi-tokio-splice.md) | Linux splice(2)-based replacement for tokio::io::copy_bidirectional that pushed 2.0 GB/s vs 1.2 GB/s through a test proxy, now superseded by tokio-splice2. | C | 🟡 Holds up in part |
| [**Arc Gateway (io_uring reverse proxy)**](proxies/shuakami-arc.md) | io_uring thread-per-core reverse proxy claiming 2-2.3x NGINX's throughput, from one 2-vCPU WSL2 run with no published raw data. | D | 🟡 Holds up in part |
| [**rpxy (HTTP reverse proxy)**](proxies/junkurihara-rust-rpxy.md) | Rust HTTP reverse proxy whose "30-60% faster than NGINX" claim was withdrawn by its author in 2026 as an artifact of Docker Desktop on macOS. | C | ❌ Doesn't hold up |

## [Circuit breakers](circuit-breakers/README.md)

**The default:** failsafe (failsafe-rs).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**recloser (lock-free circuit breaker)**](circuit-breakers/lerouxrgd-recloser.md) | Circuit breaker with atomic state instead of a mutex; about 10-17x faster than failsafe under 8-thread contention in a 2019 benchmark that mostly times the open-state rejection path. | C | 🟡 Holds up in part |

## [LLM gateways and routers](llm-gateways/README.md)

**The default:** LiteLLM proxy (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**litellm-rs**](llm-gateways/majiayu000-litellm-rs.md) | Independent Rust reimplementation of the LiteLLM gateway that served 16-21x the LiteLLM proxy's requests per second in a carefully recorded same-host run. | A | ✅ Holds up |
| [**agentgateway (LLM proxy mode)**](llm-gateways/agentgateway-agentgateway.md) | Linux Foundation Rust proxy for LLM, MCP and agent traffic whose maintainers measured 54-70x lower latency than the LiteLLM proxy at the same 3,000 QPS against a mock. | C | ✅ Holds up |
| [**TensorZero Gateway**](llm-gateways/tensorzero-tensorzero.md) | Rust LLM gateway that measured far lower latency than the LiteLLM proxy, though by less than its docs claim, and whose repository was archived in June 2026. | A | 🟡 Holds up in part |
| [**Doubleword Control Layer (dwctl)**](llm-gateways/doublewordai-control-layer-public.md) | Rust AI gateway with auth and user management that added far less latency than LiteLLM in its maker's 2025 tests, with headline 450x and 15.3x figures each taken from a different best case. | C | 🟡 Holds up in part |
| [**Fast LiteLLM (Rust acceleration for LiteLLM)**](llm-gateways/neul-labs-fast-litellm.md) | PyO3 extension that monkey-patches parts of LiteLLM; its own report shows a 1.22x average and slower token counting and routing. | C | 🟡 Holds up in part |
| [**LiteLLM Rust gateway (LITELLM_RUST_FIRST)**](llm-gateways/berriai-litellm-rust-gateway.md) | LiteLLM's Rust front end for its Python proxy: far lower overhead in vendor runs, but the big ratios came from a toy forwarder and a branch, and the shipped path covers only /v1/messages. | C | 🟡 Holds up in part |
| [**Helicone AI Gateway**](llm-gateways/helicone-ai-gateway.md) | Helicone's Rust LLM gateway, whose README comparison against a "Typical Setup" has no named or measured baseline behind it. | B | ❌ Doesn't hold up |
| [**Bhumi (Python LLM API client with a Rust core)**](llm-gateways/justrach-bhumi.md) | Python LLM client with a Rust networking core; its speed claims rest on a few hosted-API calls, and its own analysis finds async calls 2.3x slower than the openai library. | D | ❌ Doesn't hold up |
