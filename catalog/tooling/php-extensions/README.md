# Rust-powered PHP extensions

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** PHP's built-in functions or extensions (ext-grpc, ext-mongodb, openssl_*/hash) or the usual Composer package for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**graphql_accelerator (native GraphQL parser for webonyx/graphql-php)**](er1z-graphql-php-accelerator.md) | A PHP extension that swaps webonyx/graphql-php's parser for apollo-parser; about 8x faster on tiny queries and about 20x on 1-2 kB documents. | A | ✅ Holds up |
| [**grpc-php-rs (drop-in ext-grpc replacement on tonic)**](extphprs-grpc-php-rs.md) | A tonic-based drop-in for PHP's ext-grpc that roughly halves small-RPC latency on loopback and works under threaded SAPIs. | C | ✅ Holds up |
| [**mongo-php-async-driver (drop-in ext-mongodb replacement in Rust)**](danog-mongo-php-async-driver.md) | A Rust reimplementation of PHP's mongodb extension that halves client CPU per call against ext-mongodb and lets fibers run queries concurrently. | C | ✅ Holds up |
| [**tomlrs-php (TOML parser for PHP on the toml crate)**](jphenow-tomlrs-php.md) | An experimental PHP extension exposing the Rust toml crate as parse_toml(); about 18x faster than yosymfony/toml and 3x faster than the fastest pure-PHP parser on the author's file. | C | ✅ Holds up |
| [**rabbit-rs (RabbitMQ extension and Laravel queue driver)**](goopil-php-rabbit-rs.md) | A Rust RabbitMQ client for PHP whose ~8-11x win over php-amqplib comes from push versus basic_get polling in Laravel workers; on like-for-like consume it is 1.36x amqplib and slower than ext-amqp. | A | 🟡 Holds up in part |
| [**MadelineCrypto (native AES, hash and HMAC primitives for PHP)**](danog-madelinecrypto.md) | Native AES-GCM/CTR/CBC/IGE, hash and HMAC objects for MadelineProto and php-rtc; about 10x faster than openssl_encrypt on small packets, but on par with hash('sha256'). | C | 🟡 Holds up in part |
| [**SConcur (PHP concurrency library on a Rust extension, against Swoole and RoadRunner)**](sprust-sconcur.md) | Experimental PHP Fiber concurrency on a Rust async extension: 1.9-4.8x RoadRunner's throughput but about half of Swoole's or less on cheap endpoints. | C | 🟡 Holds up in part |
| [**tbela99/css (CSS parser and minifier extension for PHP)**](tbela99-css.md) | A Rust CSS parser, validator and minifier for PHP; 20-49x faster than PHP's CSS parsers but no faster than its regex minifiers, against which it wins on output size. | C | 🟡 Holds up in part |
| [**highperapp/uuid (PHP UUID library with optional Rust FFI acceleration)**](highperapp-uuid.md) | PHP UUID library whose 'up to 10x' Rust FFI claim rests on unmeasured expected ranges that themselves imply under 2x. | D | ❌ Doesn't hold up |
| [**JsonQ (Rust PHP extension for JSON document storage and queries, against plain PHP)**](mameyugo-jsonq.md) | Rust PHP extension for querying JSON files; its 2-125x-faster-than-PHP table has no source, and its benchmark script times cache hits against re-parsing the file. | D | ❌ Doesn't hold up |
