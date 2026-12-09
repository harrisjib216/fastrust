# graphql_accelerator (native GraphQL parser for webonyx/graphql-php)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PHP extension through ext-php-rs, on apollo-parser)` · `MIT` · 🟢 active

> A PHP extension that swaps webonyx/graphql-php's parser for apollo-parser; about 8x faster on tiny queries and about 20x on 1-2 kB documents.

| | |
|---|---|
| **Beats** | The pure-PHP GraphQL\Language\Parser of webonyx/graphql-php (PHP 8.5, JIT off) |
| **Claimed result** | Parser::parse median latency, pure PHP vs extension, noLocation true: tiny (28 B) 35.8 vs 4.5 µs (8.0×), kitchen-sink (1.1 kB) 1236.3 vs 62.7 µs (19.6×), SDL (2.4 kB) 2620.5 vs 131.0 µs (20.6×); geomean 12.7× over 8 queries; kitchen-sink throughput 14 800 vs 805 parses/sec; 5–8× ahead with locations on; 7–12% more memory per parse |
| **Workload** | Parse eight GraphQL documents from 28 B to 2.4 kB (queries, fragments, introspection, an SDL schema) with Parser::parse, 1,500 iterations after 100 warmups, each engine in a fresh PHP process; parse only, no validation or execution. |
| **Metric** | latency (p50 per parse) and parses/sec |
| **Hardware** | MacBook M3 Pro (aarch64), 12 logical cores and 8 GB available to an OrbStack VM |
| **OS** | Linux 7.0.5 (OrbStack devcontainer) |
| **Toolchain** | PHP 8.5.6 NTS (Xdebug 3.5.1 loaded but idle); rustc 1.95.0, cargo build --release with lto = "fat", codegen-units = 1, panic = "abort"; apollo-parser 0.8.6, ext-php-rs 0.15.14 |
| **Measured** | 2026 |
| **Last commit** | 2026-07-07 |
| **Platforms** | PHP 8.1+ on Linux and macOS with glibc; Windows not supported |
| **Install** | Build from source (cargo, Rust 1.88+, PHP sources) and enable the extension; webonyx/graphql-php then uses the native parser without code changes |
| **Links** | [repository](https://github.com/er1z/graphql-php-accelerator) · [documentation](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/README.md) · [benchmark](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md) |

## Verdict

The published runs back the claim for parsing: with noLocation the extension is 8.0x faster on a 28-byte query and 19.6x to 20.6x on 1.1-2.4 kB documents, 12.7x geomean over eight queries, and it stays 5-8x ahead with source locations on. It replaces only Parser::parse; validation and execution, usually the larger share of a GraphQL request, are unchanged.

**Why tier A:** First-party, but both scripts are in the repository and the page states the machine, PHP and rustc versions and release profile; single-machine, single-run numbers with about ±10% run-to-run variance by the author's account.

## Use it when

- A PHP GraphQL server on webonyx/graphql-php that parses large or many queries per request (no persisted-query cache)
- You can pass noLocation: true, which keeps the full parse speedup

## Skip it when

- You need a production-hardened component: the README calls it not production-ready and largely AI-written
- Windows, or hosts where you cannot build and load a custom extension
- Most of your request time is in validation and resolvers rather than parsing

## How it is fast

webonyx/graphql-php lexes and parses with a state machine written in PHP, so every character and token goes through the Zend VM. The extension registers its own Parser class before the autoloader finds the PHP one, parses the source with apollo-parser's hand-written Rust parser, and builds the same GraphQL\Language AST objects in one native pass. Per-call marshalling is fixed, so the gain grows with document size.

## What it costs

- About 7-12% more memory per parse, because the full Token chain is built eagerly
- A native extension to build and keep in step with the graphql-php version it mirrors

## Problems with the evidence

- First-party, single run on one Apple Silicon VM; the author expects about ±10% variance
- Xdebug was loaded (idle) in the PHP process, which can add some overhead to the pure-PHP side
- Cargo.toml and composer.json say MIT, but the LICENSE.txt in the repository is the GPL-3.0 text

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> PHP extension to accellerate GraphQL parser of `webonyx/graphql-php`. Written in Rust on top of [`apollo-parser`](https://crates.io/crates/apollo-parser)
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/README.md)

> This extension is not production-ready, and you are responsible for any damage caused by using it.
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/README.md)

> geomean **12.7×** faster across an 8-query latency
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> **14 800 parses/sec** on the GraphQL kitchen-sink
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> versus **805/sec** for pure PHP.
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | tiny (28 B) | 35.8 µs | 43.6 µs | 4.5 µs | 5.9 µs | 8.0× |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | kitchen-sink (1.1 kB) | 1236.3 µs | 1898.9 µs | 62.7 µs | 75.8 µs | 19.6× |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | SDL (2.4 kB) | 2620.5 µs | 4543.6 µs | 131.0 µs | 147.2 µs | 20.6× |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> Even so, the extension stays **5–8× ahead of PHP** with locations on.
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> **The extension uses ~7–12% more bytes per parse** than pure PHP.
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> Both call `Parser::parse` directly — no validator
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | Architecture | aarch64 (Macbook M3 Pro) |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | PHP | 8.5.6 NTS, Zend 4.5.6, Xdebug 3.5.1 (idle) |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> | Rust | rustc 1.95.0 (2026-04-14) |
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

> The numbers above are intentionally **single-machine, single-run**.
>
> — [github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0…](https://github.com/er1z/graphql-php-accelerator/blob/6dc1a7899463b0915766a0a7aec73af569fb2ea9/benchmarks/RESULTS.md)

</details>
